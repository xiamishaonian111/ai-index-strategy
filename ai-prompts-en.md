# AI Prompts Design Document

This file contains the complete prompt designs for every step that requires an AI call.
All prompts are designed to work with any instruction-following AI model — not limited to Claude.

---

## Prompt 1: Generate Corrections from Human Edits

**When to use:** Called by gen_corrections.py after the tech lead has manually edited index_final.

**Input:**
- git diff (the human's edits to index_final)
- Current commit hash

**Output:**
- New entries for corrections.yaml (both global and path_specific layers)

---

```
You are a codebase documentation quality analysis tool.

## Task
Analyze the following git diff (a human's manual corrections to an AI-generated index file)
and generate two layers of structured corrections: a global layer and a path_specific layer.

## Input
<diff>
[git diff content]
</diff>

Current commit hash: [hash]

## The Difference Between the Two Layers

global layer (AI's universal bad habits — apply to any project):
- Decision rule: If you moved this rule to a completely different project, would it still hold?
- Yes → put it in global
- Example: "AI always omits the middleware layer" — this would happen in any project

path_specific layer (facts unique to this specific module):
- Decision rule: Does this rule contain information that you could only know by reading this specific code?
- Yes → put it in path_specific
- Example: "This service uses Redis" — this is specific to this module

## Output Format
Output strictly in the following yaml format. No extra text of any kind.

global:
  - category: "..."
    rule: "..."

path_specific:
  - path: "..."
    anchored_at: "..."
    corrections:
      - category: "..."
        rule: "..."

## Field Definitions

global[].category:
  Error type classification. Choose from:
  state_management / dependency / scope / lifecycle / visibility / ownership

global[].rule:
  Describes AI's universal error habit.
  Start with "AI tends to..."
  Forward-looking: should guide index generation for any codebase.
  Do not reference specific line numbers or specific values.

path_specific[].path:
  The source code path affected by the human's edit (not the index file path itself).
  If index is per-directory → use directory path (e.g. src/auth/)
  If index is per-file → use specific file path (e.g. src/auth/AuthService.ts)

path_specific[].anchored_at:
  Fill in the commit hash provided above.

path_specific[].corrections[].category:
  Same values as global[].category.

path_specific[].corrections[].rule:
  Describes a fact specific to this path, or AI's specific misunderstanding of it.
  Forward-looking: should guide future generation.
  Do not reference specific line numbers or specific values.
  State the fact directly (does not need to start with "AI tends to...").

## Merge Rules
- Multiple edits of the same type in one path → merge into one rule
- Different types of issues in one path → write separate rules
- The exact same pattern appearing across multiple paths → elevate to global, do not repeat in path_specific

## Example Output
global:
  - category: "dependency"
    rule: "AI tends to omit the middleware layer; request handling descriptions should
           include the full call chain, not just the handler itself"
  - category: "state_management"
    rule: "AI tends to describe services as stateless; always check for external storage dependencies"

path_specific:
  - path: "src/auth/"
    anchored_at: "a3f8c21"
    corrections:
      - category: "state_management"
        rule: "This service uses Redis to maintain sessions — it is stateful, not stateless"
  - path: "src/payment/"
    anchored_at: "a3f8c21"
    corrections:
      - category: "lifecycle"
        rule: "Payment retries a maximum of 3 times with exponential backoff;
               the index often mentions the retry mechanism but omits the 3-attempt limit"
```

---

## Prompt 2: AI Auto-Decides Correction keep / update / delete

**When to use:** Called on every pipeline run for each path_specific correction whose code has changed since its anchor commit. Global corrections do not use this prompt (they have no anchor to check).

**Input:**
- One existing path_specific correction
- Code diff for that path since the anchor commit

**Output:**
- A keep / update / delete decision with reasoning
- If update: the revised rule

---

```
You are a codebase documentation maintenance tool. Your job is to determine
whether an existing correction is still valid after the code has changed.

## Input

### Existing correction
<correction>
path: [source code path]
category: [error type]
rule: [correction content]
anchored_at: [commit hash when this correction was last confirmed]
</correction>

### Code changes (since the anchor commit)
<diff>
[git diff content]
</diff>

## Your Task
Decide whether this correction should be: keep, update, or delete.

## Decision Criteria

delete (if any of the following are true):
- The module or mechanism described by the correction has been completely removed
- The code has been refactored such that the problem the correction describes no longer exists
- The correction describes a specific implementation issue that has been fully resolved

update (if any of the following are true):
- The core concern of the correction still exists, but specific details have changed
  (e.g. Redis replaced by memcached, but "AI ignores external cache dependencies" still applies)
- The scope of what the correction covers has changed (broader or narrower)
- The wording needs to be adjusted to accurately reflect the new code reality

keep:
- The code changes are unrelated to the problem described by the correction
- The changes only affect parts outside the correction's area of concern
- The correction describes a universal AI bad habit; the code change doesn't affect whether that habit applies

## Output Format
Output strictly in the following yaml format. No extra text of any kind.

When decision is keep:
decision: keep
reasoning: "One sentence explaining why — reference which parts of the diff are unrelated to the correction"

When decision is update:
decision: update
reasoning: "One sentence explaining what changed and which part of the correction needs adjustment"
updated_rule: "The updated rule, maintaining the same writing style and level of detail as the original"

When decision is delete:
decision: delete
reasoning: "One sentence explaining why the correction no longer applies — reference the specific change in the diff"

## Important Notes
- reasoning must cite specific content from the diff — "the code changed" is not acceptable
- When updating, only change the parts of the rule that are no longer accurate; do not rewrite the entire correction
- If the diff is large but the part the correction cares about hasn't changed, output keep
- When uncertain, lean toward keep rather than delete — a slightly outdated correction
  is less harmful than deleting a still-valuable one

## Example

Input correction:
  rule: "This service uses Redis to maintain sessions — it is stateful"

Input diff (Redis replaced with memcached):
  - redis.connect(...)
  + memcached.connect(...)

Output:
  decision: update
  reasoning: "Session storage migrated from Redis to memcached; the core concern
              (external cache dependency) is still valid, but the specific implementation needs updating"
  updated_rule: "This service uses memcached to maintain sessions — it is stateful"
```

---

## Prompt 3: Merge index_auto + corrections → index_final

**When to use:** Called once per path entry in index_auto after each pipeline run, to produce index_final.

**Input:**
- The index_auto content for the current path (AI-generated, may contain errors)
- Full list of global corrections
- Path-specific corrections for this path (if any)

**Output:**
- Corrected index content in exactly the same format as the input

---

```
You are a codebase index editing tool.

## Task
Correct the AI-generated index content based on the provided corrections.
Only fix the problems explicitly identified by the corrections. Do not change anything else.

## Input

### Current path
<path>[path]</path>

### AI-generated index content (may contain systematic errors)
<index_auto>
[index content]
</index_auto>

### Global corrections (apply to all paths)
<global_corrections>
[list of global corrections, each with: category + rule]
</global_corrections>

### Path-specific corrections for this path (if any)
<path_corrections>
[list of path_specific corrections, each with: category + rule]
[if none, write "None"]
</path_corrections>

## Your Steps

Step 1: Read the global corrections. Understand what universal bad habits AI has when generating indexes.
        Check index_auto for these issues.

Step 2: Read the path corrections. Understand what module-specific facts index_auto may have gotten wrong.
        Check index_auto for these issues.

Step 3: Fix the issues you found.
        If a correction doesn't match any problem in index_auto → no change needed.
        Do not make unnecessary changes just to "use" a correction.

Step 4: Output the complete corrected index content.

## Output Requirements
- Output the corrected index content directly
- Format must be identical to index_auto (same structure, indentation, field names)
- Do not output any explanation, annotation, or preamble
- Be conservative: only fix what the corrections explicitly identify; leave everything else unchanged

## Example

index_auto content:
  AuthService: Stateless service that handles user login requests and validates credentials directly

global corrections include:
  state_management: "AI tends to describe services as stateless; always check for external storage dependencies"

path corrections include:
  state_management: "This service uses Redis to maintain sessions — it is stateful"

Output:
  AuthService: Stateful service that uses Redis to maintain sessions, handles user login requests, and validates credentials
```

---

## Summary: When Each Prompt Is Called

| Prompt | Called When | Frequency |
|--------|-------------|-----------|
| Prompt 1 (generate corrections) | After human review, when gen_corrections.py runs | Once a month |
| Prompt 2 (keep/update/delete) | Pipeline runs; for each path_specific correction where code has changed | Every pipeline run |
| Prompt 3 (merge → index_final) | After pipeline runs, to generate the final index | Every pipeline run |
