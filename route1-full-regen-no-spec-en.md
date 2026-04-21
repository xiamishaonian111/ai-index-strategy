# Route 1: Full Regeneration, No Incremental Updates, No Spec

## When to Use
- Pipeline is an internal tool or black box that cannot be modified for incremental mode
- Team has no spec culture yet
- Fastest path to getting something working

---

## Core Design Philosophy

```
index_final = pipeline-generated content (index_auto) + human-accumulated knowledge (corrections)
```

The pipeline can be rerun, break, or be replaced at any time. The corrections file is an independent layer of human knowledge that survives all of that. If the pipeline completely breaks, you can rerun it, apply corrections, and immediately restore previous quality.

---

## Overall Architecture

```
Triggered periodically (weekly or monthly)
        ↓
Pipeline does full regeneration → index_auto (60–70% quality, has systematic errors)
        ↓
AI processes correction validity (see Phase 1 / Phase 2)
        ↓
AI merge: index_auto + valid corrections → index_final (75–80% quality)
        ↓
Output index_final (everyone on the team reads this — no per-person configuration needed)
```

---

## Phase 1 (Recommended Starting Point): Monthly Review + AI Fully Auto-Manages Corrections

**Human does exactly one thing: once a month, review index_final, fix errors, run one command.**

Correction expiry and updates are handled entirely by AI — no PRs, no approvals needed.

```
Once a month (human):
  Tech lead opens index_final
  Fixes visible errors
  Runs gen_corrections.py
  → AI generates new corrections from git diff, appends to corrections.yaml
  → Reviewed files are marked validated: true

Every pipeline run (fully automated):
  For each path_specific correction:
    Check anchor: has the code changed?
    No change → apply directly
    Changed → AI decides: keep / update / delete
            → Automatically updates corrections.yaml
            → If correction is invalid, corresponding file → validated: false

  Apply all valid corrections → generate index_final
```

**Phase 1 opens no PRs and requires no human approval for correction changes.**
AI automatically judges whether each correction still applies, and updates or removes it. The tech lead sees the results during the monthly review.

---

## Phase 2 (Optional Upgrade): Add PR Review

When the team feels AI auto-management of corrections isn't reliable enough, upgrade to Phase 2:

```
Correction becomes invalid → AI generates suggestion → auto-opens PR → human reviews and merges
```

PR format:
```markdown
## Corrections Review - YYYY-MM-DD

**1. src/auth/**
- Original correction: This service uses Redis to maintain sessions
- Code change: Redis connection logic replaced with memcached
- AI suggested update: This service uses memcached to maintain sessions
- [ ] Accept AI suggestion  [ ] Edit manually  [ ] Delete
```

Most teams will find Phase 1 sufficient and never need to move to Phase 2.

---

## corrections.yaml Format

Corrections have two layers that operate independently:

```yaml
global:                          # Applies to all paths, no anchor needed, rarely expires
  - category: "dependency"
    rule: "AI tends to omit the middleware layer; request handling descriptions should include the full call chain"
  - category: "state_management"
    rule: "AI tends to assume services are stateless; always check for external storage dependencies"
  - category: "lifecycle"
    rule: "AI often ignores retry logic in failure handling; always check whether a retry mechanism exists"

path_specific:                   # Applies only to specific paths, requires anchor
  - path: "src/auth/"
    anchored_at: "a3f8c21"
    corrections:
      - category: "state_management"
        rule: "This service uses Redis to maintain sessions — it is stateful, not stateless"
  - path: "src/payment/"
    anchored_at: "b7d2e10"
    corrections:
      - category: "lifecycle"
        rule: "Payment failure retries a maximum of 3 times with exponential backoff; the index often omits the retry limit"
```

| | global | path_specific |
|--|--------|---------------|
| Scope | All paths, including new code | Only the specified path |
| Needs anchor | No | Yes |
| Typical content | AI's universal bad habits | Module-specific facts |
| Risk of expiry | Very low (AI habits don't change) | May expire when code is refactored |
| How to decide | Would this apply to any other project? | Only knowable by reading this specific module? |

**Category values:**
state_management / dependency / scope / lifecycle / visibility / ownership

---

## Validated Flag

index_auto tracks a `validated` flag per file to show which files have been human-reviewed:

```yaml
entries:
  - path: "src/payment/"
    validated_at_commit: "a3f8c21"
    files:
      - file: "PaymentService.ts"
        validated: true       # Has been reviewed
      - file: "RefundService.ts"
        validated: false      # Newly added, not yet reviewed
      - file: "RetryHandler.ts"
        validated: false      # Newly added, not yet reviewed
```

**Validated state transition rules:**

| Trigger | Change |
|---------|--------|
| New file appears in a directory | → false |
| Human reviews and edits that file's index content | → true |
| Human reviews and finds no issues, runs approve command | → true |
| Corresponding path_specific correction becomes invalid (AI decides: delete) | → false |

`validated` is not an enforcement gate — it's a **visibility tool** that shows you which files are blind spots so you can decide whether to review them.

List all unreviewed files:
```bash
python index_tool.py list-unvalidated
```

---

## Correction Lifecycle

```
Born
  Human reviews index → fixes errors → gen_corrections.py → written to corrections.yaml

Alive (checked automatically on every pipeline run)
  global corrections → always valid, always applied
  path_specific corrections:
    Code unchanged ─────────────────────→ applied directly
    Code changed → AI decides
      keep ───────────────────────────→ update anchor, keep applying
      update ─────────────────────────→ update rule, keep applying
      delete ─────────────────────────→ removed from corrections.yaml
                                         corresponding file → validated: false

(Phase 1) delete/update executed automatically by AI
(Phase 2) delete/update opens a PR first, executed after human approval
```

**The only human entry point (Phase 1): monthly review**
- Open index_final, fix errors
- Run gen_corrections.py
- Done

---

## Monthly Review Workflow

```
1. python index_tool.py list-unvalidated
   → See which files are newly added and not yet reviewed
   → Focus on these; no need to re-read the entire index every time

2. Open index_final, fix errors
   (Plain text editing — no yaml writing required)

3. git diff HEAD -- index_final | python gen_corrections.py --commit $(git rev-parse HEAD)
   → AI auto-generates correction entries from the diff, appends to corrections.yaml
   → Edited files are automatically marked validated: true

4. If a file looks correct and needs no changes:
   python index_tool.py approve src/payment/RefundService.ts
```

---

## All AI Prompts

→ See [ai-prompts-en.md](ai-prompts-en.md)

Includes:
- Prompt 1: Generate corrections from human edits
- Prompt 2: AI auto-decides correction keep / update / delete
- Prompt 3: Merge index_auto + corrections → index_final

---

## Notes

1. Only record structural issues in corrections — not details that change frequently
   - Good: "AI always omits the middleware layer"
   - Bad: "Rate limit is 100 req/min" (this value changes constantly)

2. Keep corrections concise — 20–30 entries max. More than that usually means the pipeline itself needs to be improved.

3. index_final is the only file exposed to the team. Nobody should read index_auto directly.

4. A 60–70% index is still net positive for AI understanding, as long as global corrections cover the systematic wrong statements. The remaining errors are mostly omissions, which are far less harmful than confident wrong claims.
