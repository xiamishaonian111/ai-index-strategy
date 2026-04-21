# 路线二：增量更新，无Spec

## 适用场景
- Pipeline是黑盒，但可以接受指定目录作为输入参数
- Codebase活跃、提交频繁，全量跑成本太高
- 对index新鲜度要求高（希望每天或每次commit后更新）

---

## 与路线一的关系

路线二 = 路线一 + 一个incremental wrapper脚本

**corrections的逻辑、格式、维护方式与路线一完全相同。**
唯一的差别是pipeline运行范围：

```
路线一：每次全量跑整个codebase → 生成完整index_auto（覆盖上次）
路线二：每次只跑有变动的目录 → 生成partial index_auto → 合入上次的完整index_auto
```

---

## 整体架构

```
每次有新commit触发（或每天定时）
        ↓
wrapper脚本：git diff找出有变动的目录
        ↓
只对这些目录跑pipeline → index_auto_partial
        ↓
partial合入上次的index_auto_full → 新的index_auto_full
        ↓
merge脚本（与路线一相同）：
  检查corrections有效性 → 合并 → 输出index_final
        ↓
有needs_review → 自动开PR
```

---

## Incremental Wrapper脚本（伪代码）

```bash
#!/bin/bash

# 1. 找出有变动的目录（过去N天或自上次运行以来）
CHANGED_DIRS=$(git diff --name-only $LAST_RUN_COMMIT..HEAD \
  | awk -F/ '{print $1"/"$2}' \
  | sort -u)

if [ -z "$CHANGED_DIRS" ]; then
  echo "没有变动，跳过"
  exit 0
fi

# 2. 只对变动目录跑pipeline
for DIR in $CHANGED_DIRS; do
  run_pipeline --input "$DIR" --output "index_auto_partial/$DIR"
done

# 3. 把partial结果合入完整的index_auto_full
python merge_partial.py \
  --full index_auto_full.yaml \
  --partial index_auto_partial/ \
  --output index_auto_full.yaml

# 4. 记录本次运行的commit hash，供下次使用
git rev-parse HEAD > .last_index_run_commit

# 5. 跑corrections merge（与路线一相同）
python merge_corrections.py \
  --auto index_auto_full.yaml \
  --corrections corrections.yaml \
  --output index_final.yaml
```

---

## partial合入逻辑（merge_partial.py伪代码）

```python
def merge_partial_into_full(full_index, partial_dir):
    full = load_yaml(full_index)

    for partial_file in list_files(partial_dir):
        path = partial_file.path  # 对应的源代码目录
        new_content = load_yaml(partial_file)

        # 用新生成的内容替换full中对应path的条目
        full[path] = new_content

    return full
```

逻辑很简单：partial覆盖full中对应path的部分，其他path保持不变。

---

## 触发时机选择

| 触发方式 | 适合场景 | 注意事项 |
|----------|----------|----------|
| 每次commit后（CI钩子） | 对新鲜度要求高 | 注意pipeline调用成本 |
| 每天定时（如凌晨） | 平衡成本和新鲜度 | 最常用 |
| 每周定时 | codebase变动不频繁 | 退化为接近路线一 |
| 手动触发 | 按需更新 | 适合初期试验 |

---

## corrections触发范围说明

路线一和路线二的corrections触发范围**完全相同**：

```
无论全量还是增量，corrections检查都只针对「有git diff的文件」
没有变动的文件 → 对应的corrections不检查、不触发
```

所以两条路线在corrections积累速度、复核频率上没有差别。
路线二的优势纯粹在于**降低pipeline运行成本**和**提高更新频率**。

---

## 路线一 vs 路线二 选择建议

| | 路线一 | 路线二 |
|--|--------|--------|
| 实现复杂度 | 低 | 低（多5-10行wrapper） |
| Pipeline成本 | 高（每次全量） | 低（只跑变动部分） |
| 更新频率 | 低（成本高，不适合高频） | 高（成本低，可以每天跑） |
| index新鲜度 | 低 | 高 |
| corrections逻辑 | 相同 | 相同 |

**如果pipeline运行成本不是问题，路线一就够了。**
**如果想高频更新或控制成本，路线二只需要很小的额外工作。**
