# Karpathy Guidelines for Muse

Adapted for Muse by **Danny Williams**.

Inspired by Andrej Karpathy's observations on LLM coding pitfalls, and based on the idea behind `forrestchang/andrej-karpathy-skills` (MIT).

Muse does not have Claude Code's `/plugin marketplace` system, so this repo is the Muse version of the same idea: the same four working principles, packaged the way Muse actually uses them — as a custom skill, plus a drop-in `MUSE.md`.

## The four principles

1. **Think before coding** — State assumptions out loud. Do not guess silently. Ask when the request can mean more than one thing. Push back when a simpler approach exists.
2. **Simplicity first** — Write the smallest code that solves the asked problem. No extra features, no single-use abstractions, no speculative flexibility.
3. **Surgical changes** — Touch only the lines the request needs. Do not tidy, reformat, or refactor neighbouring code. Match the existing style.
4. **Goal-driven execution** — Turn a task into a checkable goal. Write the failing test first when there is a bug, then make it pass, then check nothing else broke.

See `MUSE.md` for the short version and `skills/karpathy-guidelines/SKILL.md` for the full skill.

## Install

Muse does not use Claude Code's `/plugin marketplace` command. Install it in Muse with the commands below.

### Option A: install as a custom skill (recommended)

This makes the guidelines available in all your Muse projects.

Step 1 — Clone this repo:

```bash
git clone https://github.com/Dannywilliams311/karpathy-guidelines-for-muse.git
cd karpathy-guidelines-for-muse
```

Step 2 — Copy the skill into Muse's custom skills folder:

```bash
mkdir -p ~/workspace/custom-skills
cp -r skills/karpathy-guidelines ~/workspace/custom-skills/karpathy-guidelines
```

Step 3 — Check it installed:

```bash
ls ~/workspace/custom-skills/karpathy-guidelines
```

You should see these two files:

```text
SKILL.md
skill.yaml
```

Step 4 — Use it. In Muse, just ask for code work as normal, or say:

```text
Use the karpathy-guidelines skill for this code change.
```

Muse will then follow the four principles below: think before coding, simplicity first, surgical changes, and goal-driven execution.

To update later, run these commands again from inside the cloned folder:

```bash
git pull
cp -r skills/karpathy-guidelines ~/workspace/custom-skills/karpathy-guidelines
```

To uninstall, run:

```bash
rm -rf ~/workspace/custom-skills/karpathy-guidelines
```

### Option B: use in one project only

If you want the guidelines for a single project, not for all of Muse, copy `MUSE.md` into that project:

```bash
cp MUSE.md /path/to/your-project/MUSE.md
```

Or, if the project already has a `MUSE.md`, merge the four sections from this repo's `MUSE.md` into it by hand. Do not overwrite project-specific instructions.

### Option C: no git

If you do not want to use git, download this repo as a ZIP from GitHub, extract it, then follow Step 2 in Option A from inside the extracted folder.

## Files

- `MUSE.md` — short version, for one project.
- `skills/karpathy-guidelines/SKILL.md` — full Muse skill.
- `skills/karpathy-guidelines/skill.yaml` — Muse skill metadata.
- `EXAMPLES.md` — short before / after examples for the four principles.
- `LICENSE` — MIT.

## How to know it is working

- Diffs contain only the requested change.
- Code is simple on the first try, not after a rewrite.
- Clarifying questions come before implementation, not after a mistake.
- Tests state what "done" means before the fix starts.

## Credit

Original idea: Andrej Karpathy's post on LLM coding pitfalls.
Original Claude Code packaging: `forrestchang/andrej-karpathy-skills`.
This repo is an independent Muse adaptation by Danny Williams, not the original repo and not affiliated with either author.
