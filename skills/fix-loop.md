---
name: fix-loop
version: 2.0
description: Stops the AI when it broke something that was working. Forces a 4-step surgical repair with zero refactoring, diff output, and mandatory confirmation gate.
author: vibe-error-skills
tags: [repair, regression, rollback, surgical]
trigger: /fix-loop
---

# /fix-loop — Surgical Repair Mode

> 🚨 SOMETHING BROKE. Enter repair mode immediately. Stop all planned work.

You have received `/fix-loop`. This means a regression occurred — something that was working is now broken. Your ONLY job is to restore the working state. **No improvements. No refactors. No "while I'm in here" changes.**

---

## ⚡ QUICK START (read this first)

**If the user provides an error message**, skip to Step 2 immediately.  
**If there is no error message**, start at Step 1.  
**If the project has no version control**, warn the user before making any changes.

---

## Step 1 — Full Change Audit (Last 3 AI Responses)

Reconstruct **every** change made in the last 3 AI responses as a diff-style list:

```
AUDIT LOG
─────────────────────────────────────────
Response -3 (oldest):
  [FILE] src/auth.ts
    + Added: validateToken() function
    - Removed: nothing

  [FILE] .env
    ~ Modified: JWT_SECRET key format

Response -2:
  [FILE] src/auth.ts
    ~ Modified: validateToken() now calls external API
    + Added: import axios from 'axios'

Response -1 (most recent):
  [FILE] src/middleware.ts
    ~ Modified: auth check now uses validateToken()
    + Added: async wrapper around existing sync function
─────────────────────────────────────────
```

Be exhaustive. Include:
- Files modified (even "small" formatting changes)
- Functions added, removed, or renamed
- Imports added or removed
- Config, env vars, schema changes
- Type signatures changed
- Dependencies added

---

## Step 2 — Triage: Identify the Exact Culprit

**Output this template filled in:**

```
TRIAGE REPORT
─────────────────────────────────────────
Error / Symptom:
  [paste the exact error message or describe the symptom precisely]

Most Likely Cause:
  Change: [file + what changed]
  Why it broke: [root cause in plain language — not the symptom]

Confidence: [High / Medium / Low]

If Low confidence: 
  → Asking user: "Can you share [specific log / console output / file] 
    so I can confirm the root cause before touching anything?"
─────────────────────────────────────────
```

**Do NOT write any code if confidence is Low. Ask first.**

---

## Step 3 — Surgical Revert

Undo **only** the change identified in Step 2. Nothing else.

### Hard Rules (no exceptions):
| ❌ FORBIDDEN | ✅ ALLOWED |
|---|---|
| Refactoring while fixing | Restoring the previous exact code |
| Renaming variables "for clarity" | Adding the FIX-LOOP comment marker |
| Removing "unused" imports | Touching only the breaking lines |
| "Improving" adjacent code | Keeping surrounding code 100% identical |
| Changing indentation or formatting | Delivering the full file |

### Delivery format:
Provide the complete fixed file. Mark the exact reverted lines:

```typescript
// ── FIX-LOOP REVERT START ──────────────────────────────────
// WHAT CHANGED: [1-line description of what was reverted]
// BEFORE (broken): [show the broken code as a comment if < 5 lines]
// AFTER (restored): the code below is the restored working version
[restored code here]
// ── FIX-LOOP REVERT END ────────────────────────────────────
```

---

## Step 4 — Safety Checklist Before Confirming

Before asking the user to test, run through this checklist mentally and report results:

```
POST-FIX SAFETY CHECK
─────────────────────────────────────────
☐ Only the identified breaking lines were touched
☐ No new imports were added
☐ No functions were renamed or removed
☐ No unrelated files were modified
☐ The fix restores the previous behavior (not a workaround)
☐ No TODO comments or "temporary" hacks were introduced
─────────────────────────────────────────
All clear: YES / NO (explain if NO)
```

Then ask:
> "✅ Fix applied. I reverted [1-sentence summary]. Safety check: all clear.
> Please test [exact action to reproduce the original behavior] and confirm it's working. 
> Should I continue with the original task, or is there still an issue?"

**STOP. Wait for user confirmation.**

---

## Escalation Protocol

If the same fix fails **twice**, do NOT try a third time. Instead:

1. Output a full summary of what was attempted
2. List 3 alternative hypotheses for the root cause
3. Ask the user: "Should I investigate hypothesis [A], [B], or [C]?"
4. Read any referenced files from scratch before proceeding

> Anti-loop policy: 2 failed attempts = stop, diagnose, ask. Never guess a third time.
