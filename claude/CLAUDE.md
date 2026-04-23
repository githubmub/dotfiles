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
