# Agent Instructions — myVoice

> Skeleton. Run the `project-stack-selection` skill against `specs/myVoice.md` to fill this in.

## Project Tier
This project is classified as: <Personal / Shared Utility / Trusted Users / Production>.

## Active Docs
- Requirements spec: `specs/myVoice.md`
- Technical stack: `TECH_STACK.md`

## Stack
- Language:
- Frontend:
- Backend:
- Database:
- Data access:
- Auth:
- Hosting:
- Package manager:

## Commands
- Install:
- Dev:
- Test:
- Build:
- Lint:
- Typecheck:

## Guardrails
- Do not change the stack without updating `TECH_STACK.md`.
- Do not add auth unless the spec requires private per-user data or admin controls.
- Do not add a separate backend unless `TECH_STACK.md` says to.
- Do not commit secrets.
- Keep implementation scoped to the active spec; Completion Conditions are the source of truth.

## Provisioning
- Cloud resources (GitHub repo, hosting project, database) are provisioned via CLI, not
  dashboards, once `~/Documents/SecondBrain/scripts/setup-provisioning-clis.sh` has been
  run one time on this machine (logs into gh/vercel/supabase/neonctl).
- The exact commands for this project's tier live in `TECH_STACK.md` under "Provisioning
  Commands." Run them yourself, or ask me to — each command still asks for your approval
  before it executes, same as any other command.
- Anything that can't be scripted (e.g. creating a new Clerk application) is flagged as a
  manual one-time dashboard step in `TECH_STACK.md` — do that first, then paste the
  resulting keys into `.env` (never into this file or `TECH_STACK.md`).

## Vault Feedback Loop
At the end of a substantial session (or when I say "wrap up" / "distill"), if a reusable
lesson, stack pitfall, or preference surfaced, write a short note to:
`~/Documents/SecondBrain/inbox/notes/YYYY-MM-DD-myVoice-session.md`

- Prefix the first line with `pro:` (portable lesson), `cube:` (work-specific), or
  `sys:` (about the tooling/workflow itself) — SecondBrain's existing inbox routing.
- Keep it short: what happened, the lesson, and the source (this repo + date).
- Only ever write to `inbox/notes/` — never edit anything under `wiki/` directly.
  SecondBrain's Quick Ingest workflow picks it up, synthesizes it, and routes it into
  `wiki/heuristics/` or `wiki/meta/system-proposals.md` on its own schedule.
