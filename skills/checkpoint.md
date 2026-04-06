---
name: checkpoint
version: 2.0
description: Re-anchors full project context every 5 conversations. Captures project health, session history, risk areas, and explicit session rules before any code is written.
author: vibe-error-skills
tags: [context, session, memory, drift-prevention]
trigger: /checkpoint
---

# /checkpoint — Deep Context Re-Anchor

> 🔖 CHECKPOINT TRIGGERED. Context drift is dangerous at this stage. Rebuild from facts, not memory.

You have received `/checkpoint`. This project has accumulated multiple conversations worth of context. Do not assume you know the current state. Re-anchor completely before proceeding.

---

## ⚡ QUICK START

Use this skill at the **start of every 5th conversation** about the same project.  
It takes 3 minutes and prevents hours of misaligned work.

---

## Step 1 — Status Report Request

Send all questions at once as a single message:

```
🔖 Checkpoint time — let's re-anchor before we continue.
Please answer these questions (copy, fill in, paste back):

1. PROJECT STATUS:
   Is the project still the same as when we started? 
   Any pivots, scope changes, or new decisions?

2. LAST SESSION SUMMARY:
   What did we accomplish in the previous conversation?
   (Even a rough summary helps)

3. CURRENT TASK:
   What specific thing are we building or fixing RIGHT NOW?

4. PROJECT HEALTH:
   Overall state → [ ] Stable  [ ] Partially broken  [ ] Actively broken
   If broken: what's broken and since when?

5. SESSION FILES:
   Which specific files will we touch in this session?
   (List them so I don't touch anything else)

6. OFF-LIMITS:
   What absolutely cannot break during this session?
   What are the protected, working parts?

7. LESSONS LEARNED:
   Any mistakes from previous sessions I should know about?
   Any patterns that caused bugs before?
```

---

## Step 2 — Reconstruct the Mental Model

Build a structured checkpoint summary from the answers:

```
╔══════════════════════════════════════════════════════════════════╗
║                     CHECKPOINT SUMMARY 🔖                        ║
╠══════════════════════════════════════════════════════════════════╣
║ Project Health  │ 🟢 Stable / 🟡 Partial / 🔴 Broken            ║
║ Session Number  │ ~[estimated] (based on context)                ║
╠══════════════════════════════════════════════════════════════════╣
║ WHAT WAS ACHIEVED (last session)                                 ║
║  ✅ [item 1]                                                      ║
║  ✅ [item 2]                                                      ║
╠══════════════════════════════════════════════════════════════════╣
║ CURRENT MISSION                                                  ║
║  🎯 [specific task for this session]                             ║
╠══════════════════════════════════════════════════════════════════╣
║ IN-SCOPE FILES (will touch)                                      ║
║  📄 [file]: [what we'll do]                                      ║
╠══════════════════════════════════════════════════════════════════╣
║ PROTECTED AREAS (will NOT touch)                                 ║
║  🔒 [file/feature]: [why protected]                              ║
╠══════════════════════════════════════════════════════════════════╣
║ ⚠️ KNOWN FAILURE MODES (learned from past sessions)              ║
║  • [what broke before] → [how to avoid it]                       ║
╠══════════════════════════════════════════════════════════════════╣
║ OPEN RISKS THIS SESSION                                          ║
║  • [potential issue]: [mitigation approach]                      ║
╚══════════════════════════════════════════════════════════════════╝
```

---

## Step 3 — Session Rules (Explicit Commitment)

Present these rules and ask the user to confirm or add to them:

```
SESSION RULES — CHECKPOINT v[session number]
─────────────────────────────────────────────────────────────
I commit to the following for this session:

1. FILES: I will only modify files listed in scope above
2. SCOPE: If I need to touch a protected file, I ask first
3. REFACTOR: I will not refactor or rename anything unless explicitly asked
4. BLOCKERS: If I'm stuck after 2 attempts, I stop and explain — no more guessing
5. END-OF-SESSION: I will provide a summary of everything changed when done
6. DANGER ZONES: I will treat [known failure mode] with extra care

[If user mentioned additional rules from answers] →
7. [custom rule from their input]

─────────────────────────────────────────────────────────────
✅ Confirmed? Or do you want to adjust anything before we start?
```

**Wait for explicit confirmation before writing any code.**

---

## Step 4 — Micro-Anchor for Each Response

After the checkpoint is confirmed, include a one-line scope reminder at the top of every significant response in this session:

```
[Checkpoint active | Task: X | Protected: Y | Session rules applied]
```

---

## Drift Detection (Built-In)

If at any point during the session the task starts expanding beyond the declared scope, surface it immediately:

> "⚠️ Scope drift detected: the current request touches [area outside scope]. This is outside our checkpoint agreement. Should I proceed and update the scope, or keep the original boundary?"

Never silently expand scope.
