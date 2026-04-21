# 路线三：一次性建Index + Spec-Driven

## 适用场景
- 团队愿意推行spec文化（新代码必须先写spec）
- 追求长期低维护成本
- 愿意在初期投入流程建设

---

## 核心思路

```
传统方式：code → (AI逆向推断) → index   ← 误差大，需要不断修正
Spec方式： spec → code，spec本身就是index ← 人写的，质量高，不需要再生成
```

分两个阶段：
- **阶段一（一次性）**：对存量代码建一个legacy_index，人工修正到满意后冻结
- **阶段二（持续）**：所有新代码必须附spec，spec自动聚合成spec_index

---

## 整体架构

```
存量代码（历史）          新代码（未来）
     ↓                        ↓
一次性生成                  开发前写spec
legacy_index                    ↓
人工修正冻结              spec文件提交到repo
     ↓                        ↓
     └──────────┬─────────────┘
                ↓
        spec_index_generator
        （自动提取spec摘要）
                ↓
           spec_index.yaml
                ↓
    ┌───────────┴───────────┐
    ↓                       ↓
Agent查询新代码          Agent查询存量代码
读spec_index → 找相关spec   读legacy_index
→ 读具体spec全文
```

---

## 阶段一：建立 legacy_index

### 步骤
1. 用pipeline对整个存量codebase做一次全量生成
2. 技术负责人review，手动修正所有错误
3. 用生成corrections的prompt（见路线一文档）提取corrections，存入corrections.yaml备用
4. 再跑一次merge，生成高质量的legacy_index
5. **冻结**：只在存量代码发生重大重构时才更新legacy_index

### 注意
- legacy_index是一次性投入，之后基本不动
- 存量代码的小改动、bug fix不需要更新legacy_index
- 只有模块级别的重构（比如整个auth模块重写）才需要重新生成对应部分

---

## 阶段二：Spec-Driven新代码

### Spec的定位
Spec不是代码注释，不是README，而是**开发前的意图文档**：
- 描述这个feature/模块要解决什么问题
- 描述关键设计决策和理由
- 描述对外暴露什么、依赖什么
- 不需要描述具体实现细节

### Spec文件放置规则
```
src/
  auth/
    specs/
      oauth2-migration.md      ← 一个feature一个spec
      session-management.md
  payment/
    specs/
      retry-logic.md
      refund-flow.md
```

### Spec文件格式（模板）

```markdown
# [Feature名称]

## 背景
这个feature要解决什么问题，为什么需要它。

## 设计决策
关键的设计选择和理由（尤其是非显而易见的选择）。

## 对外接口
这个模块/feature暴露什么，其他模块怎么使用它。

## 依赖
依赖哪些外部服务、其他模块、基础设施。

## 不在范围内
明确说明这个feature不解决什么问题（防止误解）。
```

---

## spec_index_generator

### 作用
自动扫描所有spec文件，提取摘要，生成一个轻量的spec_index.yaml。

Agent先读spec_index找到相关spec，再去读具体spec全文，避免把几百个spec全部塞进context。

### 生成逻辑（伪代码）

```python
def generate_spec_index(spec_dir):
    index = []
    for spec_file in find_all_specs(spec_dir):
        # 提取文件名、第一段（背景）、对外接口摘要
        summary = extract_summary(spec_file)
        index.append({
            'path': spec_file.path,
            'feature': spec_file.name,
            'module': spec_file.parent_dir,
            'summary': summary,   # 一句话描述
            'last_updated': spec_file.git_last_modified
        })
    write_yaml(index, 'spec_index.yaml')
```

### spec_index.yaml 格式

```yaml
specs:
  - path: "src/auth/specs/oauth2-migration.md"
    module: "src/auth/"
    feature: "oauth2-migration"
    summary: "将登录系统从自研session迁移到OAuth2，支持第三方SSO"
    last_updated: "2026-03-15"

  - path: "src/payment/specs/retry-logic.md"
    module: "src/payment/"
    feature: "retry-logic"
    summary: "支付失败后的重试机制，指数退避，最多3次，幂等保证"
    last_updated: "2026-04-01"
```

### 触发时机
- 每次有新spec文件提交时自动触发（CI钩子）
- 只需要扫描新增/修改的spec文件，增量更新spec_index即可
- 准确率接近100%（spec是人写的结构化文档，提取摘要几乎不出错）

---

## Agent查询模式

### 查询新代码（spec覆盖的部分）
```
第一步：读spec_index.yaml
        → 找到与当前任务相关的spec（1-3个）

第二步：读具体spec全文
        → 获取完整的设计意图和决策

第三步：结合spec理解代码
```

### 查询存量代码（legacy_index覆盖的部分）
```
直接读legacy_index
（如果legacy_index是per-directory的，只读相关目录的部分）
```

### Agent的system prompt配置（一次性，团队共用）
```
查询代码库信息时：
1. 先查spec_index.yaml，判断是否有对应的spec
2. 如果有spec → 读取对应spec文件全文
3. 如果没有spec（存量代码）→ 查询legacy_index
4. spec的信息优先级高于legacy_index
```

---

## 两个阶段的维护成本对比

| | 阶段一（建legacy_index） | 阶段二（spec-driven） |
|--|--------------------------|----------------------|
| 触发条件 | 一次性 + 重大重构时 | 每次新feature开发前 |
| 主要工作 | 人工review和修正 | 开发者写spec（开发流程的一部分） |
| 维护成本 | 一次性高投入 | 持续低成本 |
| 质量上限 | 中高（受pipeline质量限制） | 高（人写的） |
| 失效风险 | 存量代码大重构时 | spec和代码drift（需要流程保证） |

---

## 防止spec drift的流程建议

Spec最大的风险是实现和spec不一致。建议：

1. **PR checklist**：PR描述里加一项「是否需要更新spec」
2. **spec review作为code review的一部分**：改了某个模块，对应spec也要同步更新
3. **不强求100%同步**：spec描述意图和架构，不需要和代码每个细节对齐
   - 函数签名变了 → 不一定需要更新spec
   - 设计决策变了 → 必须更新spec

---

## 路线三 vs 路线一的选择建议

**选路线一，如果：**
- 团队推不动spec文化
- 想快速落地，不想做流程变革
- 存量代码变动频繁

**选路线三，如果：**
- 团队有意愿推行spec文化
- 新feature开发占主要工作量
- 追求长期低维护成本
- 对agent读取信息的质量要求高

**最佳实践：先走路线一，同时开始推spec文化，逐步过渡到路线三。**
legacy_index和spec_index可以长期共存，不需要一刀切。
