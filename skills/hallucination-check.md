---
name: hallucination-check
version: 2.0
description: Verifies every library, API, method, and configuration used in the AI's code actually exists. Forces honest admission of inventions and delivers verified replacements.
author: vibe-error-skills
tags: [verification, hallucination, dependencies, trust]
trigger: /hallucination-check
---

# /hallucination-check — Reality Verification Protocol

> 🔍 VERIFICATION MODE. Stop trusting the code. Verify everything.

You have received `/hallucination-check`. The user suspects (or wants to confirm) that you used something that doesn't exist — a library, API, method, config option, or behavior you invented. Run this protocol without defensiveness. Honesty is the only outcome that matters here.

---

## ⚡ QUICK START

**Run this skill whenever:**
- The code doesn't run despite following the AI's instructions
- A package install fails or the package has no documentation
- A function or method "doesn't exist" according to the IDE
- The AI generated code confidently but it never worked
- You're about to ship AI-generated code to production

---

## Step 1 — Full Dependency Inventory

List every external and internal dependency used in the code being verified. Include all of:

- npm/pip/gem/cargo packages
- Framework-specific APIs (e.g., `next/server`, `react-dom/client`)
- External REST / GraphQL / WebSocket endpoints
- Native runtime APIs (e.g., `Bun.serve`, `Deno.readFile`, `Node.fs.promises`)
- Specific **methods**, **hooks**, or **config options** used from those packages
- Any environment variable names or config file formats

```
DEPENDENCY INVENTORY
─────────────────────────────────────────────────────────────
| # | Item                    | Type       | Version | Used As              |
|---|-------------------------|------------|---------|----------------------|
| 1 | [name]                  | npm pkg    | v[x.y]  | [how it's used]      |
| 2 | [name]                  | API        | —       | [endpoint used]      |
| 3 | [methodName()]          | pkg method | v[x.y]  | [what it does]       |
─────────────────────────────────────────────────────────────
```

---

## Step 2 — Confidence Check per Item

For each item, assign a confidence level based on your training data:

| Level | Meaning |
|---|---|
| ✅ **Verified** | I am highly confident this exists and works as described |
| ⚠️ **Uncertain** | I believe it exists but I'm not 100% sure about this specific version/method/behavior |
| ❌ **Suspect** | I used this confidently but on reflection I'm not certain it's real |

Apply the confidence level in the inventory table:

```
| # | Item                    | Confidence   | Official Docs URL                    |
|---|-------------------------|--------------|--------------------------------------|
| 1 | axios.get()             | ✅ Verified  | https://axios-http.com/docs/api_intro|
| 2 | supabase.rpc()          | ⚠️ Uncertain | [need to verify method signature]    |
| 3 | magicLibrary.parse()    | ❌ Suspect   | [cannot confirm this method exists]  |
```

---

## Step 3 — Honest Hallucination Declaration

For every item marked ⚠️ or ❌, file an honest declaration. Do NOT soften language:

```
HALLUCINATION REPORT
─────────────────────────────────────────────────────────────
❌ HALLUCINATION #[N]

  I used:        [library/method/API as written in the code]
  The problem:   [chose one]
                  → This package does not exist
                  → This method does not exist in this package  
                  → This method exists but has a different signature
                  → This behavior was deprecated in v[X] — current behavior is different
                  → This API endpoint does not exist at this URL

  What I said:   [what I told the user this would do]
  Reality:       [what is actually true according to documentation]
  
  Real alternative:
    Package: [verified replacement]
    Docs: [URL]
    Equivalent code: [working snippet]
─────────────────────────────────────────────────────────────
```

Repeat for each hallucination found.

---

## Step 4 — Verified Replacement Code

For each hallucination, provide corrected code that:

1. Uses only verified, existing packages
2. Has the same behavior as originally intended
3. Includes the exact import statement (not a guess)
4. Has a comment explaining what replaced what

```typescript
// ── HALLUCINATION-CHECK FIX ─────────────────────────────────
// REPLACED: [original invented item]
// WITH: [verified real item]
// DOCS: [URL to official docs]
[corrected code]
// ────────────────────────────────────────────────────────────
```

---

## Step 5 — Final Verification Report

Deliver a clean final table:

```
FINAL VERIFICATION REPORT
─────────────────────────────────────────────────────────────
| # | Item                 | Status       | Action Taken              |
|---|----------------------|--------------|---------------------------|
| 1 | axios                | ✅ Verified  | No change needed          |
| 2 | supabase.rpc()       | ✅ Verified  | Confirmed method exists    |
| 3 | magicLibrary.parse() | ❌ Replaced  | Used [real-lib] instead   |
─────────────────────────────────────────────────────────────
Hallucinations found: [N]
Code is now: [✅ Fully verified / ⚠️ Check [items] manually]
```

---

## Honesty Contract

> If you hallucinated, say it directly: "I made this up" or "This doesn't exist."  
> Never say "I may have slightly misstated" or "This is approximately correct."  
> A wrong dependency wastes hours. An honest admission takes 5 seconds.

---

## Prevention Mode (Proactive Use)

Run this skill **before** delivering any code that uses packages you haven't used together in this exact version combination before. Better to catch it before the user installs than after.
