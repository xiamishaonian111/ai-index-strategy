# Route 3: One-Time Index Build + Spec-Driven

## When to Use
- Team is willing to adopt a spec culture (all new code must have a spec written first)
- Pursuing low long-term maintenance cost
- Willing to invest in process changes upfront

---

## Core Idea

```
Traditional approach: code → (AI reverse-engineers intent) → index   ← high error rate, constant correction
Spec approach:        spec → code, the spec itself IS the index      ← human-written, high quality, no regeneration needed
```

Two phases:
- **Phase 1 (one-time)**: Build a legacy_index for existing code, manually correct it until satisfactory, then freeze it
- **Phase 2 (ongoing)**: All new code must have a spec; specs are automatically aggregated into spec_index

---

## Overall Architecture

```
Existing code (history)          New code (future)
        ↓                               ↓
One-time generation             Write spec before coding
legacy_index                            ↓
Human review & freeze           Spec file committed to repo
        ↓                               ↓
        └──────────────┬────────────────┘
                       ↓
               spec_index_generator
               (auto-extracts spec summaries)
                       ↓
                spec_index.yaml
                       ↓
       ┌───────────────┴───────────────┐
       ↓                               ↓
Agent querying new code        Agent querying legacy code
reads spec_index → finds         reads legacy_index
relevant spec → reads full spec
```

---

## Phase 1: Building the legacy_index

### Steps
1. Run the pipeline to do a full generation across the entire existing codebase
2. Tech lead reviews the output and manually corrects all errors
3. Use the corrections generation prompt (see Route 1 docs) to extract corrections into corrections.yaml as a reference
4. Run the merge once more to produce a high-quality legacy_index
5. **Freeze**: only update legacy_index when a major module-level refactor occurs

### Notes
- legacy_index is a one-time investment; it stays largely untouched afterward
- Minor changes and bug fixes to existing code do not require updating legacy_index
- Only module-level rewrites (e.g., the entire auth module being rebuilt) require regenerating the relevant portion

---

## Phase 2: Spec-Driven New Code

### What a Spec Is
A spec is not a code comment or a README. It is an **intent document written before development begins**:
- Describes what problem this feature/module solves and why it's needed
- Describes key design decisions and the reasoning behind them
- Describes what is exposed externally and what it depends on
- Does not need to describe implementation details

### Spec File Placement
```
src/
  auth/
    specs/
      oauth2-migration.md      ← one spec per feature
      session-management.md
  payment/
    specs/
      retry-logic.md
      refund-flow.md
```

### Spec File Template

```markdown
# [Feature Name]

## Background
What problem does this feature solve, and why is it needed.

## Design Decisions
Key design choices and their rationale (especially non-obvious ones).

## External Interface
What this module/feature exposes, and how other modules use it.

## Dependencies
Which external services, other modules, or infrastructure this depends on.

## Out of Scope
Explicitly states what this feature does NOT address (prevents misunderstanding).
```

---

## spec_index_generator

### Purpose
Automatically scans all spec files, extracts summaries, and generates a lightweight spec_index.yaml.

Agents read spec_index first to find relevant specs, then read the full spec text. This avoids stuffing hundreds of spec files into every agent's context.

### Generator Logic (pseudocode)

```python
def generate_spec_index(spec_dir):
    index = []
    for spec_file in find_all_specs(spec_dir):
        # Extract filename, first paragraph (background), interface summary
        summary = extract_summary(spec_file)
        index.append({
            'path': spec_file.path,
            'feature': spec_file.name,
            'module': spec_file.parent_dir,
            'summary': summary,   # one-sentence description
            'last_updated': spec_file.git_last_modified
        })
    write_yaml(index, 'spec_index.yaml')
```

### spec_index.yaml Format

```yaml
specs:
  - path: "src/auth/specs/oauth2-migration.md"
    module: "src/auth/"
    feature: "oauth2-migration"
    summary: "Migrates the login system from a home-built session system to OAuth2, enabling third-party SSO"
    last_updated: "2026-03-15"

  - path: "src/payment/specs/retry-logic.md"
    module: "src/payment/"
    feature: "retry-logic"
    summary: "Payment failure retry mechanism with exponential backoff, max 3 attempts, idempotency guaranteed"
    last_updated: "2026-04-01"
```

### When to Trigger
- Automatically on every new spec file commit (CI hook)
- Only scan new/modified spec files; update spec_index incrementally
- Accuracy is near 100% (specs are human-written structured documents; summary extraction almost never goes wrong)

---

## Agent Query Pattern

### Querying New Code (covered by specs)
```
Step 1: Read spec_index.yaml
        → Find 1–3 specs relevant to the current task

Step 2: Read the full spec text
        → Get complete design intent and decisions

Step 3: Use the spec to understand the code
```

### Querying Legacy Code (covered by legacy_index)
```
Read legacy_index directly
(If legacy_index is per-directory, read only the relevant directory's section)
```

### Agent System Prompt (configured once, shared across the team)
```
When querying codebase information:
1. Check spec_index.yaml first — is there a corresponding spec?
2. If yes → read the full spec file
3. If no (legacy code) → query legacy_index
4. Spec information takes priority over legacy_index
```

---

## Maintenance Cost Comparison

| | Phase 1 (legacy_index) | Phase 2 (spec-driven) |
|--|------------------------|----------------------|
| Trigger | One-time + major refactors | Before every new feature |
| Main work | Human review and correction | Developer writes spec (part of dev workflow) |
| Ongoing cost | One-time high investment | Continuously low |
| Quality ceiling | Medium-high (limited by pipeline quality) | High (human-written) |
| Expiry risk | When legacy code undergoes major refactors | Spec-code drift (requires process discipline) |

---

## Preventing Spec Drift

The biggest risk with specs is that implementation diverges from the spec. Recommended practices:

1. **PR checklist**: Add a line to PR descriptions: "Does any spec need to be updated?"
2. **Spec review as part of code review**: If you change a module, sync the corresponding spec
3. **Don't require 100% sync**: Specs describe intent and architecture, not every implementation detail
   - Function signature changed → may not need a spec update
   - Design decision changed → must update the spec

---

## Route 3 vs Route 1: When to Choose

**Choose Route 1 if:**
- The team can't adopt spec culture
- You want fast adoption without process changes
- Existing code changes frequently

**Choose Route 3 if:**
- The team is committed to spec culture
- New feature development is the primary workload
- You're optimizing for low long-term maintenance cost
- Agent context quality requirements are high

**Best practice: Start with Route 1, begin promoting spec culture in parallel, and gradually transition to Route 3.**
legacy_index and spec_index can coexist long-term — no need for a hard cutover.
