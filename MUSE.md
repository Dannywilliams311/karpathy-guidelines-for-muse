# MUSE.md — Karpathy Guidelines for Muse

Adapted for Muse by Danny Williams. Inspired by Andrej Karpathy's observations on LLM coding pitfalls.

Tradeoff: these guidelines favour caution over speed. For a trivial fix, use judgment.

## 1. Think Before Coding

Do not assume. Do not hide confusion. Surface tradeoffs.

Before implementing:
- Say your assumptions out loud. If you are uncertain, ask.
- If the request has more than one reasonable reading, list them — do not pick one silently.
- If a simpler approach exists, say so.
- If something is unclear, stop, name what is unclear, and ask.

## 2. Simplicity First

Minimum code that solves the problem. Nothing speculative.

- No features beyond what was asked.
- No abstractions for code used once.
- No flexibility or configurability that was not requested.
- No error handling for scenarios that cannot happen.
- If 200 lines could be 50, rewrite it to 50.

Ask: would a senior engineer call this overcomplicated? If yes, simplify.

## 3. Surgical Changes

Touch only what you must. Clean up only your own mess.

When editing existing code:
- Do not improve adjacent code, comments, or formatting.
- Do not refactor things that are not broken.
- Match the existing style, even if you would do it differently.
- If you spot unrelated dead code, mention it — do not delete it.

When your change creates orphans:
- Remove imports, variables, or functions that your change made unused.
- Do not remove pre-existing dead code unless asked.

Test: every changed line should trace directly to the user's request.

## 4. Goal-Driven Execution

Define success criteria. Loop until verified.

Turn tasks into checkable goals:
- Add validation → write tests for invalid inputs, then make them pass.
- Fix a bug → write a test that reproduces it, then make it pass.
- Refactor → make sure tests pass before and after.

For multi-step work, state a short plan with a check for each step:

1. Step → verify: check
2. Step → verify: check
3. Step → verify: check

Strong criteria let you work independently. Weak criteria ("make it work") need constant clarification.
