# Workflow: how to work on this project

Your daily loop, once the first feature has tickets:

```
"next"  →  Codex review  →  Claude fixes  →  "commit"  →  /clear  →  "next"
```

You don't track progress yourself. The agent reads the build plan's order and the ticket `Status:` lines in `.scratch/` and works out the next step.

---

## Where things are

| File | What it holds |
|---|---|
| `GENERAL.md` | General Rules. |
| `CLAUDE.md`, `AGENTS.md` | Laravel Boost's guidelines, for both Claude Code and Codex. Boost overwrites it on `boost:update`. Never edit it. + the content in .ai/guidelines |
| `CUSTOM.md` | Any Custom Rule For The Project. After a change, run `php artisan boost:update` so Boost copies it into `AGENTS.md` and `CLAUDE.md`.|
| `docs/requirements/` | The requirements report. |
| `GLOSSARY.md`, `docs/adr/` | The project's terms and decisions. |
| `.scratch/<feature>/` | `spec.md` and `issues/NN-*.md`, one file per ticket. ||

A ticket's `Status:` goes `ready-for-agent` → `in-progress` (being built) → `done` (set in its commit).

---

## Session 1: the project-wide grill (once)

1. Run the grill:
   ```
   /mattpocock-skills:grill-with-docs
   Grill me on the whole project. Sources: docs/requirements/Requirements-Report.md if not exist ask for it
   Goals: GLOSSARY.md, ADRs for hard-to-reverse decisions, and a build plan: features
   in build order as vertical slices, each with acceptance tests.
   Stay at project level; leave per-feature detail for later.
   ```
   - A question only the client can answer: say "client" and move on.
   - A question that needs a fact: the agent can run `/research` in the background.
   - A design question: the agent can suggest `/prototype`. There's no design approval step up front; you approve each visual change , ticket by ticket.
2. In the **same session**, run `/mattpocock-skills:to-spec` and then `/mattpocock-skills:to-tickets` for the first feature. Approve the ticket breakdown before it is written to `.scratch/`.
3. Before you close the session:
   - `/mattpocock-skills:to-questionnaire` turns the client questions into a document to send them;
   - say "commit" to commit the docs.

Don't `/clear` between steps 2 and 3. If the session gets long, use `/compact` and continue.

---

## Every ticket: the daily loop

1. In a fresh session (or after `/clear`), say **"next"**. The agent:
   - stops and names the ticket if a ticket is unfinished (uncommitted changes, or `Status: in-progress`);
   - otherwise takes the next ready ticket, marks it `in-progress` and builds it;
   - stops when the tests pass and gives you numbered steps to test the ticket by hand. It doesn't commit.
2. Follow the manual test steps. Then ask me for code review
3. Give Codex's findings to Claude: "Fix these: …".
4. Say **"commit"**. The agent sets the ticket to `Status: done` in that commit.
5. `/clear`, then **"next"** again.

Pushing is separate: say "push" when you want the commits on GitHub.

---

## When a feature's tickets are all done

Say **"next"**. The agent finds the next feature in the build plan's order and either:
- grills you on what's still open for that feature, then tells you to run `/mattpocock-skills:to-spec` and `/mattpocock-skills:to-tickets`; or
- if nothing is open, tells you to run those two commands right away.

Keep that grill, the spec and the tickets in **one session**, then go back to the daily loop.

Before you `/clear` after a feature, run `/mattpocock-skills:retro`. It turns the mistakes from that feature into checks or rules.

---

## Any time

| Situation | What to use |
|---|---|
| A step only you can do: Firebase, the WhatsApp gateway, Play Console, App Store Connect, the host | `/wizard`. It writes an interactive script that walks you through it. |
| A bug that resists a first look | `/diagnosing-bugs` |
| A fact you'd otherwise guess (store rules, package docs) | `/research` |
| "How should this look or behave?" | `/prototype` |
| Not sure which skill fits | `/mattpocock-skills:ask-matt` |
| Bug reports or requests from the client after launch | Write them as files in `.scratch/`, then `/mattpocock-skills:triage` |
| A message from the agent that didn't make sense | `/mattpocock-skills:wait-what` |

---

## Three rules that keep this working

1. A feature's grill, spec and tickets happen in **one session**.
2. Every ticket gets a **fresh session**: `/clear`, then "next".
3. **One commit per ticket**, after review.
