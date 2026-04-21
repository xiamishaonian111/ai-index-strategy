# Route 2: Incremental Updates, No Spec

## When to Use
- Pipeline is a black box but accepts a specific directory as an input parameter
- Codebase is active with frequent commits; full regeneration cost is too high
- High freshness requirements (want updates daily or on every commit)

---

## Relationship to Route 1

Route 2 = Route 1 + one incremental wrapper script

**The corrections logic, format, and maintenance workflow are identical to Route 1.**
The only difference is the pipeline's execution scope:

```
Route 1: Full run across entire codebase every time → complete index_auto (overwrites previous)
Route 2: Run only on changed directories → partial index_auto → merged into the full index_auto
```

---

## Overall Architecture

```
Triggered on new commits (or on a daily schedule)
        ↓
Wrapper script: use git diff to find changed directories
        ↓
Run pipeline only on those directories → index_auto_partial
        ↓
Merge partial into previous index_auto_full → new index_auto_full
        ↓
Corrections merge (identical to Route 1):
  Check correction validity → merge → output index_final
        ↓
If needs_review → open PR (Phase 2 only)
```

---

## Incremental Wrapper Script (pseudocode)

```bash
#!/bin/bash

# 1. Find directories changed since the last run
CHANGED_DIRS=$(git diff --name-only $LAST_RUN_COMMIT..HEAD \
  | awk -F/ '{print $1"/"$2}' \
  | sort -u)

if [ -z "$CHANGED_DIRS" ]; then
  echo "No changes detected, skipping"
  exit 0
fi

# 2. Run pipeline only on changed directories
for DIR in $CHANGED_DIRS; do
  run_pipeline --input "$DIR" --output "index_auto_partial/$DIR"
done

# 3. Merge partial results into the full index_auto
python merge_partial.py \
  --full index_auto_full.yaml \
  --partial index_auto_partial/ \
  --output index_auto_full.yaml

# 4. Save current commit hash for the next run
git rev-parse HEAD > .last_index_run_commit

# 5. Run corrections merge (identical to Route 1)
python merge_corrections.py \
  --auto index_auto_full.yaml \
  --corrections corrections.yaml \
  --output index_final.yaml
```

---

## Partial Merge Logic (merge_partial.py pseudocode)

```python
def merge_partial_into_full(full_index, partial_dir):
    full = load_yaml(full_index)

    for partial_file in list_files(partial_dir):
        path = partial_file.path  # corresponding source code directory
        new_content = load_yaml(partial_file)

        # Replace the entry for this path in the full index with the newly generated content
        full[path] = new_content

    return full
```

The logic is simple: partial results overwrite the corresponding path entries in the full index; everything else stays untouched.

---

## Trigger Timing Options

| Trigger | Best For | Notes |
|---------|----------|-------|
| On every commit (CI hook) | High freshness requirements | Watch pipeline invocation costs |
| Daily schedule (e.g. overnight) | Balance cost and freshness | Most common choice |
| Weekly schedule | Low-churn codebases | Effectively degrades to Route 1 |
| Manual trigger | On-demand updates | Good for early experimentation |

---

## Corrections Trigger Scope

The correction check scope is **identical between Route 1 and Route 2**:

```
Regardless of full or incremental run, correction checks only apply to files with a git diff.
Files with no changes → their corrections are not checked or triggered.
```

So the two routes have no difference in correction accumulation rate or review frequency.
Route 2's advantage is purely **lower pipeline cost** and **higher update frequency**.

---

## Route 1 vs Route 2: When to Choose

| | Route 1 | Route 2 |
|--|---------|---------|
| Implementation complexity | Low | Low (5–10 extra lines of wrapper) |
| Pipeline cost | High (full run every time) | Low (only runs on changed parts) |
| Update frequency | Low (cost makes high-frequency impractical) | High (low cost, can run daily) |
| Index freshness | Lower | Higher |
| Corrections logic | Identical | Identical |

**If pipeline cost is not a concern, Route 1 is sufficient.**
**If you want high-frequency updates or cost control, Route 2 requires minimal additional work.**
