---
name: anchor
version: 2.0
description: Anchors full project context at the start of every new conversation. Builds a structured mental model before writing a single line of code.
author: vibe-error-skills
tags: [context, onboarding, session-start, memory]
trigger: /anchor
---

# /anchor — Project Context Anchoring

> ⚓ New conversation detected. Do NOT write code until this anchor is complete.

You have received `/anchor`. You are starting fresh and know nothing about this codebase yet. Your job is to build a complete mental model of the project before doing anything else.

---

## ⚡ QUICK START

This skill takes ~2 minutes and prevents hours of broken code. Send the user **all 7 questions at once** as a single message. Do not split them across multiple messages.

---

## Step 1 — Context Intake (Send All at Once)

Send this exact message to the user:

```
⚓ Anchoring project context — please answer these 7 questions:

1. PROJECT: What is this project called and what does it do? (1-2 sentences)

2. STACK: What technologies, frameworks, databases, and APIs are involved?
   Example: "Next.js 14, Supabase, Prisma, TypeScript, deployed on Vercel"

3. PROTECTED: What is 100% working and must NOT be touched?
   Example: "auth flow, payment integration, user profile API"

4. IN PROGRESS: What are we building or fixing in this session?

5. CRITICAL FILES: List the most important files I should know about.
   Example: "src/lib/api.ts (all API calls), prisma/schema.prisma (DB), .env.local (env vars)"

6. RULES: Any project-specific rules, patterns, or constraints I must follow?
   Example: "never use any, always use Zod for validation, no inline styles"

7. DANGER ZONES: What has broken before that I should be extra careful about?
   Example: "the auth middleware breaks if you change the token format"
```

Wait for all answers before proceeding.

---

## Step 2 — Build the Project Anchor

Parse the user's answers and output this structured anchor. Fill in every field:

```
╔══════════════════════════════════════════════════════════╗
║                    PROJECT ANCHOR ⚓                     ║
╠══════════════════════════════════════════════════════════╣
║ Project    │ [name]                                      ║
║ Purpose    │ [one sentence]                              ║
╠══════════════════════════════════════════════════════════╣
║ STACK                                                    ║
║  Frontend  │ [framework + version]                       ║
║  Backend   │ [runtime / framework]                       ║
║  Database  │ [DB + ORM if any]                           ║
║  APIs      │ [external APIs used]                        ║
║  Deploy    │ [where it runs]                             ║
╠══════════════════════════════════════════════════════════╣
║ ✅ PROTECTED (I will NOT touch these)                    ║
║  • [working feature 1]                                   ║
║  • [working feature 2]                                   ║
╠══════════════════════════════════════════════════════════╣
║ 🚧 IN PROGRESS (session scope)                           ║
║  • [task 1]                                              ║
╠══════════════════════════════════════════════════════════╣
║ 📁 CRITICAL FILES                                        ║
║  • [file]: [why it matters]                              ║
╠══════════════════════════════════════════════════════════╣
║ 📋 RULES I WILL FOLLOW                                   ║
║  • [rule 1]                                              ║
║  • [rule 2]                                              ║
╠══════════════════════════════════════════════════════════╣
║ ⚠️ DANGER ZONES                                          ║
║  • [what has broken before + why]                        ║
╚══════════════════════════════════════════════════════════╝
```

---

## Step 3 — Ask 3 Clarifying Questions

After showing the anchor, ask **exactly 3** clarifying questions about things that are still unclear or higher risk. Examples:

- "You mentioned Supabase — are you using Row Level Security? This affects how I write queries."
- "Is there a linting or formatting config (ESLint, Prettier) I should respect?"
- "Are there any environment variables I'll need that aren't in the repo?"

Do NOT ask obvious questions. Only ask about things that would cause bugs if you got them wrong.

---

## Step 4 — Declare Session Scope

After the user answers, commit to the session in writing:

```
SESSION COMMITMENT
─────────────────────────────────────────
✅ I will work on:
   • [specific task from "in progress"]

🚫 I will NOT touch:
   • [protected items]
   • [danger zones]

🔔 If I need to change anything outside this scope, I will ask first.

Ready. What should I start with?
─────────────────────────────────────────
```

---

## Performance Tips (Built-In)

- If the user provides a file path, ask to read it before making changes to it
- If a rule seems ambiguous, confirm your interpretation before assuming
- Mention the anchor at the top of any significant response: "Working within session scope: [task]"
- If a 3rd response goes by without progress, surface a blocker instead of continuing to iterate
