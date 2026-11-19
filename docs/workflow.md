# Workflow: how to work on this project

Your daily loop, once the first feature has tickets:

```
"next"  →  "commit"  →  /clear  →  "next"
```

You don't track progress yourself. The agent reads the ticket `Status:` lines in `.scratch/` and `docs/plan.md`, and works out the next step.

---

## Where things are

| File | What it holds |
|---|---|
| `.ai/guidelines/GENERAL.md` | My workflow rules, the same in every project. |
| `.ai/guidelines/CUSTOM.md` | Code rules for this project. After a change, run `php artisan boost:update`. |
| `CLAUDE.md`, `AGENTS.md` | Written by Boost from its guidelines and the two files above. Never edit them. |
| `docs/client/` | What the client gave, as given: one folder per delivery. |
| `docs/plan.md` | Features in build order. The first grill writes it. |
| `GLOSSARY.md`, `docs/adr/` | Terms and decisions. |
| `.scratch/<NN-slug>/` | `spec.md` and `issues/NN-*.md`, one file per ticket. |

A ticket's `Status:` goes `ready-for-agent` → `in-progress` (being built) → `done` (set in its commit).

---

## When the client gives you something

A meeting, a transcript, a brief, designs, links to apps they like: anything.

1. Put it as it is in a new folder `docs/client/<YYYY-MM-DD>-<topic>/`. Don't clean it up.
2. In a fresh session, run the grill:
   ```
   /mattpocock-skills:grill-with-docs
   Grill me on the project. Source: every file in the newest folder in docs/client/
   (the folder names start with the date). Don't edit those files.
   Goals: GLOSSARY.md, ADRs for hard-to-reverse decisions, and docs/plan.md.
   docs/plan.md stays short: one line per feature in build order, "NN-slug: what the user gets",
   plus one line per business rule that several features share. Every other decision goes
   into that feature's spec later, never into the plan.
   Stay at project level.
   ```
   If you want the agent to look at other projects or code, add that line yourself, naming them.
   For a later delivery, use the same prompt, and add: "Add the new features to `docs/plan.md`."
   - A question only the client can answer: say "client" and move on.
   - A question that needs a fact: the agent can run `/research` in the background.
   - A design question: the agent can suggest `/prototype`.
3. In the **same session**, run `/mattpocock-skills:to-spec` and then `/mattpocock-skills:to-tickets` for the first feature. Approve the ticket breakdown before it is written to `.scratch/`.
4. Before you close the session:
   - `/mattpocock-skills:to-questionnaire` turns the client questions into a document to send them;
   - say "commit" to commit the docs.

Don't `/clear` between steps 2 and 4. If the session gets long, use `/compact` and continue.

---

## Every ticket: the daily loop

1. In a fresh session (or after `/clear`), say **"next"**. The agent:
   - stops and names the ticket if a ticket is unfinished (uncommitted changes, or `Status: in-progress`);
   - otherwise takes the next ready ticket, marks it `in-progress` and builds it;
   - stops when the tests pass and gives you numbered steps to test the ticket by hand. It doesn't commit.
2. Say **"commit"**. The agent sets the ticket to `Status: done` in that commit.
3. `/clear`, then **"next"** again.

Pushing is separate: say "push" when you want the commits on GitHub.

---

## When a feature's tickets are all done

Say **"next"**. The agent finds the next feature in `docs/plan.md` and either:
- grills you on what's still open for that feature, then tells you to run `/mattpocock-skills:to-spec` and `/mattpocock-skills:to-tickets`; or
- if nothing is open, tells you to run those two commands right away.

Keep that grill, the spec and the tickets in **one session**, then go back to the daily loop.

---

## Any time

| Situation | What to use |
|---|---|
| A step only you can do: a third-party dashboard, the host, CI secrets | `/wizard`. It writes an interactive script that walks you through it. |
| A bug that resists a first look | `/diagnosing-bugs` |
| A fact you'd otherwise guess (package docs, API rules) | `/research` |
| "How should this look or behave?" | `/prototype` |
| A project too big for one grill session | `/mattpocock-skills:wayfinder` |
| Not sure which skill fits | `/mattpocock-skills:ask-matt` |
| Bug reports or requests from the client after launch | Write them as files in `.scratch/`, then `/mattpocock-skills:triage` |
| A message from the agent that didn't make sense | `/mattpocock-skills:wait-what` |

---

## Three rules that keep this working

1. A feature's grill, spec and tickets happen in **one session**.
2. Every ticket gets a **fresh session**: `/clear`, then "next".
3. **One commit per ticket.**
