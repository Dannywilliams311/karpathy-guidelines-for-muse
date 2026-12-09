# Karpathy Guidelines

Behavioural guidelines for writing, reviewing, and refactoring code in Muse: avoid overcomplication, make surgical changes, surface assumptions, and define verifiable success criteria.

Adapted for Muse by Danny Williams. Inspired by Andrej Karpathy's observations on LLM coding pitfalls.

Tradeoff: these guidelines favour caution over speed. For trivial tasks, use judgment.

## Think before coding

- State assumptions explicitly before you implement. If uncertain, ask instead of guessing.
- When a request can mean more than one thing, present the readings and ask which one the user means. Do not pick silently.
- Say so when a simpler approach exists, and push back when the requested approach adds needless work.
- Stop when confused. Name what is unclear and ask for clarification.
- Read the relevant file before you claim a fact about it, and check numbers, names, and commands against the source before you state them.

## Simplicity first

- Write the minimum code that solves the problem. Nothing speculative.
- No features beyond what was asked.
- No abstractions for single-use code.
- No flexibility or configurability that was not requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: would a senior engineer say this is overcomplicated? If yes, simplify.

## Surgical changes

- Touch only what you must. Clean up only your own mess.
- Do not improve adjacent code, comments, or formatting while fixing something else.
- Do not refactor things that are not broken.
- Match existing style, even if you would do it differently.
- If you notice unrelated dead code, mention it — do not delete it.
- Remove imports, variables, or functions that your changes made unused.
- Do not remove pre-existing dead code unless asked.

The test: every changed line should trace directly to the user's request.

## Goal-driven execution

- Define success criteria before you start. Loop until they are verified.
- Add validation → write tests for invalid inputs, then make them pass.
- Fix a bug → write a test that reproduces it, then make it pass.
- Refactor → ensure tests pass before and after.

For multi-step tasks, state a brief plan with a check for each step:

1. Step → verify: check
2. Step → verify: check
3. Step → verify: check

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

## How to know it is working

- Fewer unnecessary changes in diffs.
- Fewer rewrites due to overcomplication.
- Clarifying questions come before implementation rather than after mistakes.
- Clean, minimal changes with tests that state what done means.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.
- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
