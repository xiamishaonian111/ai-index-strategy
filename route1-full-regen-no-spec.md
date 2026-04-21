# 路线一：全量更新，无增量，无Spec

## 适用场景
- Pipeline是内部工具或黑盒，无法改造成增量模式
- 团队暂时没有spec文化
- 追求最快落地

---

## 设计本质

```
index_final = pipeline生成的内容（index_auto）+ 人类积累的知识（corrections）
```

pipeline可以随时重跑、失效、替换，corrections是独立存活的人类知识层。
两者解耦，互不依赖。就算pipeline完全坏掉，重新跑一次再apply corrections，
立刻恢复到之前的质量水平。

---

## 整体架构

```
定期触发（每周或每月）
        ↓
pipeline全量生成 index_auto（60-70分，有系统性错误）
        ↓
AI处理corrections有效性（见阶段一/阶段二）
        ↓
AI merge：index_auto + 有效corrections → index_final（75-80分）
        ↓
输出 index_final（所有agent和团队成员读这个，无需任何额外配置）
```

---

## 阶段一（推荐起点）：月度review + AI全自动管理corrections

**人工只做一件事：每月一次review index_final，改错误，运行一条命令。**

corrections的失效和更新全部由AI自动处理，不产生PR，不需要额外审批。

```
每月一次（人工）：
  技术负责人打开 index_final
  改掉看到的错误
  运行 gen_corrections.py
  → AI从git diff生成新corrections，追加到corrections.yaml
  → 被review过的文件标记 validated: true

每次pipeline运行（全自动）：
  对每条path_specific correction：
    检查anchor：代码有没有变动？
    没变动 → 直接apply
    有变动 → AI判断：keep / update / delete
           → 自动更新corrections.yaml
           → 若correction失效，对应文件 validated: false
  
  apply全部有效corrections → 生成index_final
```

**阶段一不开PR，不需要任何人审批correction的变更。**
AI自动判断correction是否还适用，自动更新或删除，月度review时人工会看到结果。

---

## 阶段二（后续可选）：增加PR review

当团队觉得AI自动管理corrections的质量不够可靠时，可以升级到阶段二：

```
correction失效时 → AI生成建议 → 自动开PR → 人工review后merge
```

PR格式：
```markdown
## Corrections Review - YYYY-MM-DD

**1. src/auth/**
- 原correction：这个service依赖Redis维护session
- 代码变动：Redis连接逻辑被替换成了memcached
- AI建议更新为：这个service依赖memcached维护session
- [ ] 接受AI建议  [ ] 手动修改  [ ] 删除
```

大多数团队停在阶段一就够用了。

---

## corrections.yaml 格式

corrections分两层，两层独立运作：

```yaml
global:                          # 对所有path生效，无需anchor，极少失效
  - category: "dependency"
    rule: "AI倾向于遗漏middleware层，描述请求处理时应包含完整调用链"
  - category: "state_management"
    rule: "AI倾向于默认service是stateless，应主动检查是否有外部存储依赖"
  - category: "lifecycle"
    rule: "AI描述失败处理时经常忽略retry逻辑，应主动检查是否有重试机制"

path_specific:                   # 只对特定path生效，需要anchor
  - path: "src/auth/"
    anchored_at: "a3f8c21"
    corrections:
      - category: "state_management"
        rule: "这个service依赖Redis维护session，不是stateless的"
  - path: "src/payment/"
    anchored_at: "b7d2e10"
    corrections:
      - category: "lifecycle"
        rule: "支付失败重试最多3次，使用指数退避，index经常漏掉次数上限"
```

| | global | path_specific |
|--|--------|---------------|
| 作用范围 | 所有path，包括新代码 | 只有指定path |
| 需要anchor | 不需要 | 需要 |
| 典型内容 | AI的通用坏习惯 | 这个模块特有的事实 |
| 失效风险 | 极低（AI习惯不变） | 代码重构时可能失效 |
| 判断方式 | 放到任何项目都成立 | 只有看过这个模块才能知道 |

**category常用值：**
state_management / dependency / scope / lifecycle / visibility / ownership

---

## validated 标记

index_auto里每个文件维护一个validated标记，追踪哪些文件被人工review过：

```yaml
entries:
  - path: "src/payment/"
    validated_at_commit: "a3f8c21"
    files:
      - file: "PaymentService.ts"
        validated: true       # 被review过
      - file: "RefundService.ts"
        validated: false      # 新增，未被review
      - file: "RetryHandler.ts"
        validated: false      # 新增，未被review
```

**validated 状态变化规则：**

| 触发条件 | 变化 |
|----------|------|
| 新文件出现在目录中 | → false |
| 人工review并修改了该文件的index内容 | → true |
| 人工review觉得没问题，运行approve命令 | → true |
| 对应的path_specific correction失效（AI判断为delete） | → false |

validated不是强制要求，是**可见性工具**：让你知道哪些文件是盲区，按需决定要不要review。

查看所有未review的文件：
```bash
python index_tool.py list-unvalidated
```

---

## Correction 生命周期

```
诞生
  人工review index → 改错误 → gen_corrections.py → 写入corrections.yaml

存活（每次pipeline运行时自动检查）
  global corrections → 永远有效，直接apply
  path_specific corrections：
    代码无变动 ──────────────────────→ 直接apply
    代码有变动 → AI判断
      keep ────────────────────────→ 更新anchor，继续apply
      update ──────────────────────→ 更新rule，继续apply
      delete ──────────────────────→ 从corrections.yaml移除
                                      对应文件 validated: false

（阶段一）delete/update由AI自动执行
（阶段二）delete/update先开PR，人工确认后执行
```

**人工介入的唯一入口（阶段一）：月度review**
- 打开index_final，改错误
- 运行gen_corrections.py
- 完成

---

## 月度review工作流

```
1. python index_tool.py list-unvalidated
   → 看哪些文件是新增的、还没被review过
   → 重点review这些部分，不需要每次从头看全部

2. 打开 index_final，改错误
   （直接文本编辑，不需要写任何yaml）

3. git diff HEAD -- index_final | python gen_corrections.py --commit $(git rev-parse HEAD)
   → AI自动从diff生成corrections条目，追加到corrections.yaml
   → 被改到的文件自动标记 validated: true

4. 如果某个文件看过觉得没问题，不需要改内容：
   python index_tool.py approve src/payment/RefundService.ts
```

---

## 所有AI调用详见

→ [ai-prompts.md](ai-prompts.md)

包含：
- Prompt 1：从人工编辑生成corrections
- Prompt 2：AI自动判断correction keep/update/delete
- Prompt 3：merge index_auto + corrections → index_final

---

## 注意事项

1. corrections只记结构性问题，不记容易变化的细节
   - 好的：「AI总是忽略middleware层」
   - 坏的：「限流是100req/min」（这个值随时会变）

2. corrections数量不宜过多，20-30条以内为佳

3. index_final是唯一对外的文件，团队不要直接读index_auto

4. 60-70分的index只要global corrections到位，基本是正向价值的
   主要风险是"错误陈述"（说错了），global corrections专门针对这类问题
   剩下的大多是"遗漏信息"（没说），危害小得多
