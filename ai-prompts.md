# AI Prompts 设计文档

本文件收录所有需要调用AI的环节的完整prompt设计。
每个prompt都可以直接用于任何支持指令的AI模型（不限于Claude）。

---

## Prompt 1：从人工编辑生成 corrections

**使用时机：** 技术负责人手动修改了index_final之后，运行gen_corrections.py时调用。

**输入：**
- git diff（人工对index_final所做的改动）
- 当前commit hash

**输出：**
- corrections.yaml的新增内容（global + path_specific两层）

---

```
你是一个代码库文档质量分析工具。

## 任务
分析以下git diff（人工对AI生成的index文件所做的修正），
生成两层structured corrections：global层和path_specific层。

## 输入
<diff>
[git diff内容]
</diff>

当前commit hash：[hash]

## 两层corrections的区别

global层（AI的通用坏习惯，适用于任何项目）：
- 判断标准：把这条rule放到一个完全不同的项目里，它还成立吗？
- 成立 → 放global
- 例如："AI总是忽略middleware层"——任何项目都会这样

path_specific层（这个模块特有的事实）：
- 判断标准：这条rule里包含了只有看过这个具体代码才能知道的信息？
- 是 → 放path_specific
- 例如："这个service依赖Redis"——只有这个模块才有

## 输出格式
严格输出以下yaml格式，不要有任何多余文字：

global:
  - category: "..."
    rule: "..."

path_specific:
  - path: "..."
    anchored_at: "..."
    corrections:
      - category: "..."
        rule: "..."

## 字段说明

global[].category：
  错误类型分类，从以下选择：
  state_management / dependency / scope / lifecycle / visibility / ownership

global[].rule：
  描述AI的通用错误习惯
  以"AI倾向于…"开头
  面向未来，能指导对任意代码的index生成
  不描述具体行号或具体值

path_specific[].path：
  人工修改涉及的源代码模块路径（不是index文件本身的路径）
  index是per-directory的 → 填目录路径（如 src/auth/）
  index是per-file的 → 填具体文件路径（如 src/auth/AuthService.ts）

path_specific[].anchored_at：
  填入上面提供的commit hash

path_specific[].corrections[].category：
  同global的category

path_specific[].corrections[].rule：
  描述这个path特有的事实或AI对它的特定误解
  面向未来，不描述具体行号或具体值
  直接陈述事实（不需要以"AI倾向于"开头）

## 合并规则
- 同一类问题的多处修正 → 合并为一条rule
- 不同类问题 → 写多条
- 多个不同path出现完全相同的问题模式 → 提升为global，不在path_specific里重复

## 示例输出
global:
  - category: "dependency"
    rule: "AI倾向于遗漏middleware层，描述请求处理流程时应包含完整调用链，
           不能只描述handler本身"
  - category: "state_management"
    rule: "AI倾向于将service描述为stateless，应主动检查是否存在外部存储依赖"

path_specific:
  - path: "src/auth/"
    anchored_at: "a3f8c21"
    corrections:
      - category: "state_management"
        rule: "这个service依赖Redis维护session，是stateful的，
               不要描述成stateless"
  - path: "src/payment/"
    anchored_at: "a3f8c21"
    corrections:
      - category: "lifecycle"
        rule: "支付失败重试上限是3次，使用指数退避策略，
               index里经常只提重试机制但漏掉次数上限"
```

---

## Prompt 2：AI自动判断 correction keep / update / delete

**使用时机：** 每次pipeline运行时，对有代码变动的path_specific correction调用。
global corrections不需要调用此prompt（global不检查anchor）。

**输入：**
- 一条现有的path_specific correction
- 该path自anchor commit以来的代码diff

**输出：**
- keep / update / delete 决策 + reasoning
- 如果是update，输出更新后的rule

---

```
你是一个代码库文档维护工具，负责判断现有correction在代码变动后是否仍然有效。

## 输入

### 现有correction
<correction>
path: [源代码路径]
category: [错误类型]
rule: [correction内容]
anchored_at: [上次确认时的commit hash]
</correction>

### 代码变动（自anchor commit以来）
<diff>
[git diff内容]
</diff>

## 你的任务
判断这条correction应该：keep（保留）、update（更新）、还是delete（删除）。

## 判断标准

delete（满足任意一条）：
- correction描述的模块或机制已被完全移除
- 代码已重构到correction所描述的问题不再存在
- correction描述的是一个已被彻底修正的实现问题

update（满足任意一条）：
- correction的核心关注点仍然存在，但具体细节变了
  （例如从Redis换成memcached，但"AI容易忽略外部存储依赖"这个问题还在）
- correction描述的范围变了（覆盖内容变多或变少）
- correction的措辞需要调整才能准确反映新的代码现实

keep：
- 代码变动与correction描述的问题无关
- 变动只涉及correction关注点以外的部分
- correction描述的是AI的通用错误习惯，代码变动不影响这个习惯的适用性

## 输出格式
严格按以下yaml格式输出，不要有任何多余文字：

decision为keep时：
decision: keep
reasoning: "一句话说明为什么keep，指出diff里哪些内容与correction无关"

decision为update时：
decision: update
reasoning: "一句话说明哪里变了，correction哪部分需要调整"
updated_rule: "更新后的rule，保持与原rule相同的写作风格和粒度"

decision为delete时：
decision: delete
reasoning: "一句话说明为什么不再适用，指出diff里的具体变动"

## 注意事项
- reasoning必须具体引用diff里的内容，不能只说"代码变了"
- update时只改rule里不再准确的部分，不要改变correction的整体方向
- 如果diff很大但correction关注的那部分没有变，应该输出keep
- 不确定时倾向于keep，宁可保留一条略微过时的correction，
  也不要删掉一条仍然有价值的correction

## 示例

输入correction：
  rule: "这个service依赖Redis维护session，是stateful的"

输入diff（Redis被替换成了memcached）：
  - redis.connect(...)
  + memcached.connect(...)

输出：
  decision: update
  reasoning: "session存储从Redis迁移到了memcached，correction的核心关注点
              （外部缓存依赖）仍然有效，但具体实现细节需要更新"
  updated_rule: "这个service依赖memcached维护session，是stateful的"
```

---

## Prompt 3：merge index_auto + corrections → index_final

**使用时机：** 每次pipeline运行后，将index_auto和有效corrections合并成index_final时调用。
对index_auto里的每一个path entry调用一次。

**输入：**
- 当前path的index_auto内容（AI自动生成，可能有错误）
- global corrections列表（全部）
- 该path对应的path_specific corrections（如果有）

**输出：**
- 修正后的index内容，格式与input完全一致

---

```
你是一个代码库index编辑工具。

## 任务
根据提供的corrections，修正AI自动生成的index内容。
只修正corrections明确指出的问题，不改动其他内容。

## 输入

### 当前path
<path>[路径]</path>

### AI自动生成的index内容（可能包含系统性错误）
<index_auto>
[index内容]
</index_auto>

### Global corrections（对所有path适用）
<global_corrections>
[global corrections列表，每条格式：category + rule]
</global_corrections>

### 此path的专项corrections（如果有）
<path_corrections>
[path_specific corrections列表，每条格式：category + rule]
[如果没有，填"无"]
</path_corrections>

## 你的工作步骤

第一步：阅读global corrections，理解AI在生成index时有哪些通用坏习惯。
        对照index_auto，检查是否存在这些问题。

第二步：阅读path corrections，理解这个模块有哪些特定事实是index_auto可能搞错的。
        对照index_auto，检查是否存在这些问题。

第三步：修正发现的问题。
        没有发现问题的correction → 不需要做任何改动。
        不要为了"用上correction"而做不必要的改动。

第四步：输出修正后的完整index内容。

## 输出要求
- 直接输出修正后的index内容
- 格式与index_auto完全一致（不改变结构、缩进、字段名）
- 不要输出任何解释、注释或前言
- 改动要保守：只改corrections明确指出的问题，其他内容保持原样

## 示例

index_auto内容：
  AuthService: 无状态服务，处理用户登录请求，直接验证credentials

global corrections包含：
  state_management: "AI倾向于将service描述为stateless，应主动检查是否有外部存储依赖"

path corrections包含：
  state_management: "这个service依赖Redis维护session，是stateful的"

输出：
  AuthService: 有状态服务，依赖Redis维护session，处理用户登录请求，验证credentials
  （注：index_auto错误描述为无状态，已根据correction修正）

实际输出时不要包含"注："这样的说明，直接输出修正后的内容。
```

---

## 各prompt的调用时机总结

| Prompt | 调用时机 | 调用频率 |
|--------|----------|----------|
| Prompt 1（生成corrections） | 人工review后运行gen_corrections.py | 每月一次 |
| Prompt 2（keep/update/delete） | pipeline运行时，对有代码变动的path_specific correction | 每次pipeline运行 |
| Prompt 3（merge生成index_final） | pipeline运行后，生成最终index | 每次pipeline运行 |
