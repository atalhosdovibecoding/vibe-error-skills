# 🛡️ Vibe Error Skills

> Stop the AI infinite loop. For real.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Skills](https://img.shields.io/badge/Skills-5%20included-brightgreen)](./skills/)
[![Version](https://img.shields.io/badge/version-2.0-blue)](./skills/)
[![Compatible with Claude Code](https://img.shields.io/badge/Claude%20Code-✅%20Native-blueviolet)](https://claude.ai)
[![Compatible with Antigravity](https://img.shields.io/badge/Antigravity-✅%20Skills-orange)](https://antigravity.dev)
[![Compatible with Cursor](https://img.shields.io/badge/Cursor-✅%20cursorrules-00bcd4)](https://cursor.sh)

A set of **5 production-grade skills** for Claude Code, Antigravity, Cursor, Windsurf, and any AI coding tool — that solve the **#1 vibe coding problem**: the AI breaks everything when your project gets big.

---

## 🎯 The Problem

- You ask the AI to fix a button → it fixes the button **and breaks the database**
- You start a new conversation → it **forgets everything** that was already working
- You paste the error → it **invents a library** that doesn't exist, confidently

These 5 skills end that loop permanently.

---

## 📦 Skills at a Glance

| Command | What It Does | Use When |
|---|---|---|
| [`/fix-loop`](#fix-loop) | Surgical repair with 4-step triage, diff output, safety checklist | Something broke that was working |
| [`/anchor`](#anchor) | Full context intake before any code — builds structured mental model | Starting a new conversation |
| [`/debug-only`](#debug-only) | Scope-locked single error fix with root cause analysis | One specific error to fix |
| [`/checkpoint`](#checkpoint) | Deep re-anchor every 5 sessions with health status and session rules | 5th+ conversation on same project |
| [`/hallucination-check`](#hallucination-check) | Dependency verification with confidence levels and honest admission | AI generated code with unknown packages |

---

## 🚀 Installation

### Claude Code

```bash
# Clone the repo
git clone https://github.com/yourusername/vibe-error-skills.git

# Copy all skills to your Claude skills directory
cp vibe-error-skills/skills/*.md ~/.claude/skills/
```

Then use slash commands in any conversation:

```
/fix-loop
/anchor
/debug-only
/checkpoint
/hallucination-check
```

> **Verify installation:** Start a new Claude Code conversation and type `/anchor` — it should activate immediately.

---

### Antigravity

```bash
# Inside your project directory
mkdir -p .agents/skills

# Copy all skills
cp path/to/vibe-error-skills/skills/*.md .agents/skills/
```

Activate by typing the command in conversation:

```
/fix-loop
/anchor
```

Or reference by name: *"use the debug-only skill"* / *"activate checkpoint"*

> **Note:** Skills in `.agents/skills/` are project-scoped. For global use, add them to your Antigravity global config.

---

### Cursor / Windsurf

```bash
# In your project root — append all skills
cat vibe-error-skills/skills/*.md >> .cursorrules

# Or add a single skill
cat vibe-error-skills/skills/fix-loop.md >> .cursorrules
```

Copy only the content **after** the YAML frontmatter (after the second `---` line).

> **Performance tip for Cursor:** Add skills to `.cursorrules` selectively. Loading all 5 at once increases context size. Add only the ones you use most.

---

### ChatGPT Custom Instructions

1. Open **Settings → Personalization → Custom Instructions**
2. Open a `.md` skill file and copy all content **after the frontmatter** (after the second `---`)
3. Paste into the **"How would you like ChatGPT to respond?"** field
4. For multiple skills, separate with `---` between each

> **Best practice:** Use one skill per conversation goal. Don't paste all 5 at once — pick the one that matches your session type.

---

### Gemini AI Studio

1. Open a project or conversation in **Gemini AI Studio**
2. Click **System Instructions** (top of the page)
3. Copy the skill content (after the frontmatter `---`)
4. Paste and click **Save**

---

### Any Other AI Tool

Every skill is a plain-text prompt. Paste the body of any `.md` file (after the frontmatter) directly into:
- System prompt fields
- Custom instruction boxes
- Context files (`.clinerules`, `.aiderignore`, etc.)
- Chat at the start of a session

---

## 📖 How to Use Each Skill

---

### /fix-loop

**Trigger:** Something broke that was working before.

**What it does:**
1. Audits the last 3 AI responses as a structured diff
2. Identifies the single culprit change with a triage report
3. Reverts **only** that change with a marked code block
4. Runs a 6-item safety checklist before confirming
5. Escalates to 3-hypothesis mode if the same fix fails twice

**Usage example:**
```
User: The login is broken after you added the new profile page.
AI: /fix-loop [activates]

→ AI outputs the audit log
→ AI identifies: "auth middleware was changed in response -2"
→ AI reverts only that function
→ AI confirms: "Fix applied. Please test by logging in."
```

**Do NOT use for:** New features, refactors, or improvements. Only for regressions.

---

### /anchor

**Trigger:** Starting a new conversation about an existing project.

**What it does:**
1. Sends 7 structured context questions in one message
2. Builds a visual project anchor table (stack, protected areas, rules, danger zones)
3. Asks 3 risk-focused clarifying questions
4. Declares session scope in writing before any code

**Usage example:**
```
User: /anchor  [at the start of a new chat]

→ AI sends 7-question intake form
→ User fills in answers
→ AI outputs the structured anchor table
→ AI commits: "I will work on X and NOT touch Y"
```

**Best practice:** Run this at the start of **every** new conversation, not just the first one. AI context resets between conversations.

---

### /debug-only

**Trigger:** You have one specific error and want it fixed — nothing else.

**What it does:**
1. Classifies the error type before any code
2. Explains the root cause in plain language
3. Declares exact scope: what changes, what stays untouched
4. Delivers the full fixed file with marked changes
5. Flags any other bugs noticed but keeps them out of scope

**Usage example:**
```
User: /debug-only
Error: "Cannot read properties of undefined (reading 'map')"
File: src/components/ProductList.tsx line 42

→ AI classifies: Runtime error, data access
→ AI explains: "The products array is undefined on first render"
→ AI declares scope: only ProductList.tsx, only the map() call
→ AI delivers fix with // DEBUG-ONLY markers
→ AI notes: "I noticed an unused import in line 3 — flagged for later, not touched now"
```

**Do NOT use for:** Situations where you're not sure what the error is. Use `/fix-loop` instead.

---

### /checkpoint

**Trigger:** You're starting the 5th+ conversation on the same project.

**What it does:**
1. Sends a 7-question status report request
2. Rebuilds a full mental model with health indicator (🟢/🟡/🔴)
3. Captures lessons learned from previous sessions
4. Sets explicit session rules and asks for confirmation
5. Adds drift detection to every response in the session

**Usage example:**
```
User: /checkpoint  [at start of 6th conversation about the project]

→ AI sends status report questions
→ User answers: "we fixed auth, now working on payments, don't touch the cart"
→ AI outputs checkpoint summary with health: 🟢 Stable
→ AI commits to session rules
→ User confirms → work begins with drift protection active
```

**Pro tip:** Combine `/anchor` (session 1) + `/checkpoint` (session 5+) for maximum context stability.

---

### /hallucination-check

**Trigger:** AI generated code with packages or methods you've never heard of.

**What it does:**
1. Inventories every dependency, API, and method used
2. Assigns a confidence level: ✅ Verified / ⚠️ Uncertain / ❌ Suspect
3. Files an honest hallucination declaration for each invented item
4. Delivers verified replacement code with real docs links
5. Outputs a final report table with action taken per item

**Usage example:**
```
User: /hallucination-check  [after AI generated code with unknown packages]

→ AI lists: axios (✅), supabase.rpc() (⚠️ uncertain), magicParser.extract() (❌ suspect)
→ AI declares: "magicParser does not exist. I invented it."
→ AI delivers corrected code using a real verified package
→ Final table shows: 1 hallucination found, replaced with [real-lib]
```

**Run this proactively:** Before installing any package the AI recommended that you can't find on npm/pip.

---

## 🔥 Power Combos

| Situation | Skills to Use |
|---|---|
| Starting a project after a long break | `/checkpoint` → then work |
| AI broke the app during a refactor | `/fix-loop` → confirm → `/anchor` for next session |
| Code passes lint but doesn't work at runtime | `/hallucination-check` → `/debug-only` |
| Starting a completely new AI conversation mid-project | `/anchor` (always) |
| AI keeps "forgetting" your project rules | `/anchor` + add rules to session commitment |
| Shipping AI-generated code to production | `/hallucination-check` (mandatory) |

---

## 📁 Repository Structure

```
vibe-error-skills/
├── README.md                        ← This file
└── skills/
    ├── fix-loop.md                  ← v2.0: 4-step surgical repair with triage
    ├── anchor.md                    ← v2.0: Full context intake with anchor table
    ├── debug-only.md                ← v2.0: Scope-locked error fix with certainty gate
    ├── checkpoint.md                ← v2.0: Deep re-anchor with drift detection
    └── hallucination-check.md       ← v2.0: Dependency verification with confidence levels
```

---

## 🛠️ Compatibility

| Tool | Status | Install Method |
|---|---|---|
| Claude Code | ✅ Native slash commands | `cp skills/*.md ~/.claude/skills/` |
| Antigravity | ✅ Native skills | Drop into `.agents/skills/` |
| Cursor | ✅ Via `.cursorrules` | `cat skills/*.md >> .cursorrules` |
| Windsurf | ✅ Via system prompt | Paste into system instructions |
| ChatGPT | ✅ Via custom instructions | Paste into "How to respond" field |
| Gemini AI Studio | ✅ Via system instructions | Paste into system instructions box |
| Aider | ✅ Via conventions file | Add to `.aider.conf.yml` or paste at session start |
| Any AI tool | ✅ Paste the prompt | Copy skill body into any system prompt field |

---

## 🤝 Contributing

Got a skill idea? Your PR is welcome.

**To contribute a new skill:**

1. Fork this repo
2. Create `skills/your-skill-name.md`
3. Follow the frontmatter format:

```yaml
---
name: your-skill-name
version: 1.0
description: One clear sentence on what this skill prevents or fixes.
author: your-github-username
tags: [relevant, tags]
trigger: /your-command
---
```

4. Write the skill in the same format: Quick Start → Steps → Core Constraint
5. Test in at least 2 AI tools before submitting
6. Open a PR with: what the skill prevents, a real-world scenario where you needed it

**What we're looking for:**
- Skills that prevent specific, real failure modes
- Direct, jargon-free language
- One skill = one clearly defined behavior
- No overlap with existing skills (or a clear reason why a variant is needed)

---

## 📜 License

MIT — use freely in personal or commercial projects.

---

## 🙏 Credits

Built for developers who ship with AI and need guardrails that actually work.

> *"The best AI session is the one where nothing breaks that was already working."*

---

<p align="center">
  <strong>🛡️ Stop the loop. Ship with confidence.</strong>
</p>
