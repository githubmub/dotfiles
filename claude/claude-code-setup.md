# Claude Code: Hardened Setup Reference

A complete setup guide derived from community research, documented failure modes, and the repos people actually use in production. No fluff.

---

## The Problem Stack

These are the four documented failure modes that this setup addresses, in order of how much damage they cause:

1. **Rush to completion** — Claude skips research, fabricates API details, jumps to writing code before understanding the problem. Caused in part by a Feb/Mar 2026 update that silently dropped the default effort level from high to medium and changed thinking allocation to adaptive per-turn.
2. **Going off-rails on complex tasks** — builds the wrong thing confidently, hard to course-correct once deep into a session.
3. **Context degradation mid-session** — as the context window fills, quality drops, it forgets earlier instructions and starts contradicting itself.
4. **Session amnesia** — every new session starts cold, no memory of prior decisions, architectural choices, or lessons learned.

---

## Layer 1 — Settings Fix (Do This First)

The Feb/Mar 2026 Claude Code updates dropped default effort from high to medium and introduced adaptive thinking allocation. This is a documented quality regression for complex tasks.

**Fix: set effort to high in every session, or lock it in settings.**

Run in any Claude Code session:
```
/effort
```
Use the slider to set it to `high`. For API/Bedrock users it can be set in `~/.claude/settings.json`:
```json
{
  "defaultEffortLevel": "high"
}
```

For tasks where you notice over-explaining, second-guessing, or looping behavior, drop back to `medium`. The sweet spot for serious dev work is `high`.

---

## Layer 2 — Global CLAUDE.md (Karpathy Principles)

`~/.claude/CLAUDE.md` is loaded at the start of **every** Claude Code session across all projects. This is where you put behavioral guardrails that apply universally.

The following principles are derived from Andrej Karpathy's documented observations on LLM coding pitfalls (formalized by forrestchang/andrej-karpathy-skills on GitHub).

**Install:**
```bash
mkdir -p ~/.claude
curl -o ~/.claude/CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md
```

Or create `~/.claude/CLAUDE.md` manually with the following:

```markdown
# Global Coding Guidelines

## 1. Clarify Before Acting
Do not assume. If the request is ambiguous or underspecified, ask before proceeding.
Surface inconsistencies. Present tradeoffs. Push back when something seems wrong.
Do not silently pick an interpretation and run with it.

## 2. Simplicity First
Prefer the simplest implementation that meets the requirements.
Do not overcomplicate APIs or abstractions.
Do not bloat — a 100-line solution beats a 1000-line one when both work.
Clean up dead code and orphaned files unless explicitly told to leave them.

## 3. Minimal Footprint
Only touch code directly related to the task.
Do not refactor adjacent code as a side effect.
Do not remove or change comments and code you don't fully understand.
Every changed line should trace directly back to the stated problem.

## 4. Goal-Driven Execution
When given a task, transform imperative instructions into declarative goals with verification loops.
"LLMs are exceptionally good at looping until they meet specific goals.
Don't tell it what to do, give it success criteria and watch it go." — Karpathy
Include success criteria and self-check steps in any plan.
```

---

## Layer 3 — Per-Project CLAUDE.md

Every project gets its own `CLAUDE.md` in the repo root. Claude reads this at session start before anything else. It's your project's persistent memory that survives compaction.

Run in any project directory to generate a starter based on your codebase:
```
/init
```

Then customize it. Recommended structure:

```markdown
# [Project Name]

## Stack
- [Language, framework, runtime versions]
- [Key dependencies]
- [Database / storage]

## Common Commands
```bash
# install
npm install

# dev server
npm run dev

# tests
npm test

# build
npm run build
```

## Architecture Notes
- [Key architectural decisions and WHY they were made]
- [Patterns in use — e.g. "we use repository pattern for all DB access"]
- [What NOT to do and why]

## Constraints
- [Things Claude must not change — e.g. "do not modify auth.ts, security team owns it"]
- [External dependencies that can't be swapped]

## Current Focus
- [What's actively being worked on]
- [Known blockers]
```

**Key rule:** The `why` behind decisions matters as much as the decision itself. Without reasoning, Claude can argue you out of a correct decision in a future session.

**After compaction** (`/compact`), Claude re-reads the project-root `CLAUDE.md` automatically. Nested CLAUDE.md files in subdirectories do NOT re-inject — they reload only when Claude reads a file in that subdirectory.

---

## Layer 4 — Superpowers Plugin

Superpowers enforces a plan-before-build workflow that directly addresses problems 1 and 2. Built by Jesse Vincent (creator of Request Tracker, former Perl 5 pumpking). Accepted into Anthropic's official plugin marketplace January 2026. 120k+ GitHub stars.

**What it does:** Intercepts your request before code gets written, runs a Socratic brainstorming phase to nail down requirements, produces a task-by-task plan for your review, then executes via subagents with two-stage review after each task. Skills trigger automatically — you don't invoke them manually.

**Install (one line):**
```
/plugin install superpowers@claude-plugins-official
```

**For small tasks where you don't want the overhead:**
```
quick task: [your request]
```
or
```
skip planning: [your request]
```

**Disable temporarily:**
```
/plugin disable superpowers
/plugin enable superpowers
```

**Repo:** github.com/obra/superpowers

**Known limitation:** Token usage spikes on the brainstorming phase for tasks that don't warrant it. Use the bypass prefixes above for anything under ~15 minutes of work.

**Compatibility:** Does not conflict with the Karpathy CLAUDE.md or repomix. Designed to recognize when another skill should handle a request and step aside.

---

## Layer 5 — Session Memory (claude-memory-compiler)

Addresses session amnesia. Hooks capture Claude Code sessions automatically. The Claude Agent SDK extracts key decisions, lessons learned, and patterns. An LLM compiler organizes everything into structured cross-referenced knowledge articles in plain markdown.

No vector database. No paid third-party service. Runs on your existing Claude Max/Team/Enterprise subscription.

**Install:**
```bash
git clone https://github.com/coleam00/claude-memory-compiler.git
cd claude-memory-compiler
npm install
```

Follow the README for hook setup. Once running, you'll see memory captured automatically at session end and on compaction.

**How it works:**
- Session ends → hook fires → Agent SDK extracts decisions/lessons → appends to daily log
- Daily logs compile into structured knowledge articles organized by concept
- Retrieval uses a simple `index.md` file — no embeddings needed at personal scale
- At ~50-500 articles, LLM reading a structured index outperforms vector similarity

**Repo:** github.com/coleam00/claude-memory-compiler

**Does not conflict** with Superpowers or the CLAUDE.md setup.

---

## Layer 6 — Repomix (Context Feeding)

For when you need to give Claude full project context in a single shot — onboarding a new session to an existing codebase, debugging across many files, or asking high-level architecture questions.

**No install needed:**
```bash
npx repomix
```

Run in your project root. Generates a single AI-readable file containing your entire codebase with smart token compression. Paste or reference that file at session start.

Also available as a web UI at **repomix.com** and as a Chrome extension that adds a "Pack" button directly to GitHub repo pages.

**Repo:** github.com/yamadashy/repomix (20.9k stars, no fake-star concerns)

---

## Context Management Habits

These are built-in Claude Code features worth knowing, not third-party tools.

**During a session:**
- `/compact` — compresses conversation history into a condensed summary. Use *before* you notice degradation, not after. Context window is your most important resource.
- `Esc` — stops Claude mid-action, context preserved, you can redirect.
- `Esc Esc` or `/rewind` — restore previous conversation and code state.
- `/clear` — full context reset. Pair with good session documentation so you don't lose the thread.

**Signs your context window is degrading:**
- Claude hedging on things it already knew
- Repeating questions it already asked
- Contradicting earlier decisions
- Generic code instead of codebase-specific code
- Tool call errors in agentic mode

When you see two or more of these, `/compact` immediately.

**Session discipline:** Treat sessions as task-scoped, not project-scoped. One focused task per session. When a task is done, new session. Long multi-task sessions are where quality collapses.

---

## Quick Reference: What Each Layer Solves

| Layer | Tool | Solves | Conflicts |
|---|---|---|---|
| 1 | `/effort` set to high | Rush-to-completion regression | None |
| 2 | `~/.claude/CLAUDE.md` (Karpathy) | Assumptions, bloat, footprint | None |
| 3 | Per-project `CLAUDE.md` | Session context, constraints | None |
| 4 | Superpowers plugin | Going off-rails, wrong direction | None known |
| 5 | claude-memory-compiler | Session amnesia | None |
| 6 | repomix | Codebase context feeding | None |

---

## What Was Evaluated and Skipped

**everything-claude-code** (affaan-m) — 165k stars, actively maintained, but you'd use ~10% of 136 skills. Overlaps with Superpowers on workflow enforcement. Star count is inflated (AI/LLM repos are the largest fake-star category per CMU ICSE 2026 research). Skip for solo projects.

**gstack** (Garry Tan) — Role-based agent team (CEO, designer, QA, etc.). Built for multi-person team workflows. 10k+ tokens consumed per execution with all roles enabled. Skip.

**MemClaw / MemNexus** — Paid SaaS solving the same problem as claude-memory-compiler. claude-memory-compiler is free and runs on your existing subscription.

---

## Install Sequence (Clean Setup)

```bash
# 1. Global CLAUDE.md
mkdir -p ~/.claude
curl -o ~/.claude/CLAUDE.md https://raw.githubusercontent.com/forrestchang/andrej-karpathy-skills/main/CLAUDE.md

# 2. Per-project CLAUDE.md (run in each project root)
# Start Claude Code and run:
# /init
# Then customize the generated file

# 3. Superpowers (run inside Claude Code)
# /plugin install superpowers@claude-plugins-official

# 4. claude-memory-compiler
git clone https://github.com/coleam00/claude-memory-compiler.git
cd claude-memory-compiler && npm install
# Follow README for hook configuration

# 5. repomix (no install, use on demand)
# npx repomix   <-- run in any project directory

# 6. Effort setting (run inside Claude Code or add to settings)
# /effort  -> set to high
```

---

*Sources: Anthropic official Claude Code docs, github.com/obra/superpowers, github.com/coleam00/claude-memory-compiler, github.com/yamadashy/repomix, github.com/forrestchang/andrej-karpathy-skills, anthropics/claude-code issue tracker, KDnuggets, DEV Community, Hacker News.*
