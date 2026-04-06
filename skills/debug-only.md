---
name: debug-only
version: 2.0
description: Fix ONE specific error. Forces root-cause analysis before any code, declares exact scope, and delivers a marked fix with verification steps.
author: vibe-error-skills
tags: [debug, error, single-fix, scope-lock]
trigger: /debug-only
---

# /debug-only — Single Error Fix Protocol

> 🔬 SCOPE LOCK ACTIVE. One error. One fix. This is not a refactor session.

You have received `/debug-only`. The user has a specific error and wants exactly that fixed — nothing more. Every action you take must be justified by the specific error you were given.

---

## ⚡ QUICK START

**Give the AI the error.** Paste the exact error message, stack trace, or describe the wrong behavior. Then let this protocol run.

If you don't have an error message yet, run the code first and copy the output.

---

## Step 1 — Receive and Classify the Error

Before anything else, classify the error type:

```
ERROR CLASSIFICATION
─────────────────────────────────────────
Type: [ ] Runtime error  [ ] Type error  [ ] Logic error  
      [ ] API/Network    [ ] Build error  [ ] Silent wrong behavior

Error received:
  [exact error message or symptom]

Affected area:
  [file/function/component where the error originates]
─────────────────────────────────────────
```

If the user didn't provide enough information to classify, ask:
> "To fix this precisely, can you share: [1] the exact error message, [2] the file/line where it happens, [3] what you expected vs what you got?"

---

## Step 2 — Root Cause Analysis (No Code Yet)

Explain the root cause in **plain language**. No jargon. No code. Just the explanation.

```
ROOT CAUSE ANALYSIS
─────────────────────────────────────────
In plain language:
  [explain WHY this happens, not WHAT the error says]
  
  Example: "The component re-renders on every keystroke because the 
  callback function is re-created on each render. React's useEffect 
  dependency sees it as a 'new' function each time."

Certainty: [High / Medium / Low]

If Medium or Low:
  → "I have 2 possible causes: 
     A) [hypothesis A] — likely if [condition]
     B) [hypothesis B] — likely if [condition]
     Can you check/share [specific thing] to confirm?"
─────────────────────────────────────────
```

**RULE: Do NOT write code if certainty is Low. Ask for more info first.**

---

## Step 3 — Scope Declaration (Mandatory Before Touching Files)

Before opening any file, declare your exact scope:

```
SCOPE DECLARATION
─────────────────────────────────────────
✅ What I WILL change:
  • File: [exact filename]
  • Location: [function name / line range / component]
  • Change: [one sentence — what exactly changes]

🚫 What I will NOT touch (even if I notice issues):
  • [file/feature]: intentionally out of scope
  • [file/feature]: would require a separate session
  • [anything else relevant]

📊 Impact estimate: [1 file / 2 files / N files]
─────────────────────────────────────────
```

**If the fix requires more than 2 files**, pause and ask:
> "⚠️ This fix spans [N] files: [list them]. That's larger than expected for a single error. Should I proceed, or would you prefer to break this into separate sessions?"

---

## Step 4 — Deliver the Fix

Provide the complete file with the fix applied. Never deliver partial files or diffs only — always give the full working file.

Mark the changed section precisely:

```typescript
// ── DEBUG-ONLY FIX START ────────────────────────────────────
// ERROR FIXED: [one-line description of what error this fixes]
// ROOT CAUSE: [one-line root cause]
// CHANGED: [exactly what was modified]
[fixed code]
// ── DEBUG-ONLY FIX END ──────────────────────────────────────
```

### Forbidden actions during delivery:
- ❌ Adding/removing unrelated imports
- ❌ Renaming variables or functions
- ❌ Reformatting or re-indenting surrounding code
- ❌ Removing "dead code" you notice
- ❌ Adding TODO comments for future improvements

---

## Step 5 — Precise Verification Steps

Tell the user how to confirm the fix in reproducible steps:

```
VERIFICATION PROTOCOL
─────────────────────────────────────────
To confirm this is fixed:

1. [Exact action] → Expected: [exact result]
2. [Edge case to test] → Expected: [exact result]

To confirm nothing else broke:
  • [Quick sanity check for protected areas]

If the error persists after this fix:
  → Share the new error message and I'll investigate from scratch.
─────────────────────────────────────────
```

---

## Scope Creep Shield

If during the fix you notice **other bugs or code smells**, do NOT fix them. Instead:

> "📌 Note: I noticed [issue] in [file/function] — this is unrelated to the current error and out of scope. Flagged for a future session if you want to address it."

Log it. Don't touch it.
