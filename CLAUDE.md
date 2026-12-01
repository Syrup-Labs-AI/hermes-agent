# Hermes Agent (fork)

## 0. READ `AGENTS.md` FIRST, AND IT IS NOT OURS

`AGENTS.md` at this root is UPSTREAM's development guide, written by the Hermes Agent
maintainers at NousResearch, not by Alan. Measured 2026-12-01: this checkout carries 945
commits and its most recent merge came from `NousResearch/fix/nit-154637-debug-summary-hardening`.
That file governs how code in this repository is written, and its routing table sends you to a
per-directory `AGENTS.md` that loads when you work there. Read it before editing anything.

This file does NOT override it. This file says only what is true because Alan forks it.

## 1. Never edit upstream's rules to suit the estate

`AGENTS.md`, the per-area `AGENTS.md` files, `CONTRIBUTING.md`, `SECURITY.md`, `SOUL.md` and
the translated copies are upstream's. Changing one to make an estate rule fit turns every
future merge from upstream into a conflict in the one file that explains the repository.
If an estate rule and an upstream rule genuinely collide, say so and ask; do not resolve it
by editing their file.

Upstream caps `AGENTS.md` at 12k characters and each root-to-area chain at 30k, enforced by
`python scripts/check`. Run it before claiming a docs change is safe.

## 2. Which estate rules still apply

The estate-wide rules are `AGENTS.md` in the `xxOS` repository. Only these three reach into
someone else's codebase, and they are about conduct, not about code style:

- Section 1, never report something configured that you did not run, and unreachable is not
  absent. Name the command.
- Section 6, the six stops (money, sending or publishing outside the estate, permanent
  deletes, keys, new accounts, DNS) are asked first as a multiple-choice question. Opening a
  pull request against the upstream project is publishing outside the estate, so it is a stop.
- Section 11, no em dash or `--` in prose that Alan will read, and the commit trailer below.

Upstream's conventions win on everything else in this repository: formatting, commit subject
style, test layout, naming. Where this file and upstream disagree, upstream wins.

## 3. Two names, one hyphen apart, and a third thing entirely

`SyrupLabsAI/hermes-agent` and `Syrup-Labs-AI/hermes-agent` are both in this session's scope
and a remote naming one may redirect to the other, which proves nothing about access
(`xxOS/scripts/remote-truth.sh --check`). Neither is the upstream project.

Separately: "Hermes" in Alan's own estate usually means his scheduled agent on the PC and the
VM, which is NOT this codebase. A question about his cron jobs, his Telegram lane or his task
board is about that Hermes, not this one. The `hermes` skill in xxOS covers it.

## 4. Conventions

Follow upstream's commit style. On top of it, every agent commit carries the trailer
`Seat: <id>, Machine: <host>, At: <iso>` on one line (xxOS AGENTS.md section 11,
RULINGS 2026-11-17); an AI identity as co-author (`noreply@anthropic.com`, `[bot]`) is
refused. Never push to `main` directly.
