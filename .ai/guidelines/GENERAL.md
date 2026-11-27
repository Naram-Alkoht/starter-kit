## Naram's workflow rules

These rules are the same in every project. Never edit this file. Put every new rule in `.ai/guidelines/CUSTOM.md`, then run `php artisan boost:update`.

- Client input: `docs/client/`. What the client gave (meeting notes, transcripts, briefs, designs, reference apps), one folder per delivery, as given. Never edit them.
- Plan: `docs/plan.md`. The features in build order, one line each (`NN-slug: what the user gets`). The first grill writes it. A feature's folder is `.scratch/<NN-slug>/`.
- Terms: `GLOSSARY.md`. Decisions: `docs/adr/`.
- How Naram works day to day: `docs/workflow.md`. When the workflow changes, update that file too.
- Laravel Boost writes `CLAUDE.md`, `AGENTS.md`, `.mcp.json`, `.codex/config.toml` and its skills (`.claude/skills/`, `.agents/skills/`). `boost:update` rewrites them, so never edit them.

## What's next

When Naram says "next", "what's next" or "continue", work out the next step yourself. Don't ask him which feature or ticket comes next.

1. **Unfinished ticket?** Run `git status`. If there are uncommitted changes, or a ticket has `Status: in-progress`, say which ticket it is and stop. It has to be reviewed and committed first.
2. **Next ticket.** In `.scratch/*/issues/`, take the open tickets whose `Blocked by` tickets are all `done`. Pick the one in the lowest-numbered feature folder, lowest ticket number first. Then:
   - state its title and path;
   - set its `Status: in-progress`;
   - build it with `/tdd`;
   - stop once its tests pass, and give Naram the manual test steps (see "Manual test steps"). **Don't commit.**

   If this session has already built another ticket, tell Naram to `/clear` and say "next" again.
3. **No open tickets: next feature.** Take the first feature in `docs/plan.md` that has no `.scratch/<NN-slug>/spec.md`. Say which feature it is and what's still open for it.
   - Open questions: grill on them (the `grilling` and `domain-modeling` skills).
   - Nothing open: tell Naram to run `/mattpocock-skills:to-spec`, then `/mattpocock-skills:to-tickets`.
4. **No `docs/plan.md`:** the next step is the project-wide `/mattpocock-skills:grill-with-docs` (see `docs/workflow.md`). Say so.
5. **Every feature in `docs/plan.md` has a spec and every ticket is `done`:** say that every feature is done, and stop.

When Naram asks for a ticket's commit, set its `Status: done` in that same commit.

## Writing tests

Write the smallest set of tests that shows the app works and reaches the coverage minimum of `composer test:deploy`.

- One test for each behavior or decision. Don't add a second test that catches the same defect.
- Cases that differ only in their input go in one test (a dataset or several `expect()`s), not one test each.
- Don't test framework behavior or repeat a declaration's text. Test what this project configures through what it does.

## Running tests

- `composer test` runs every test **without coverage** (`test:all`), plus type coverage, lint and PHPStan. This is the check after a ticket.
- Coverage (minimum 90%) runs only in `composer test:deploy`, and only Naram runs it, by hand, before a deploy. Never run coverage yourself.
- Run Pest in parallel with `--processes=8`, not the default: on Naram's laptop it is about two times faster.

## Manual test steps

When a ticket is finished, and before Naram commits, give him numbered steps to test it by hand: where to go (URL, page or command), what to enter or click, and what he should see at each step. Include the main flow and the error case the ticket is most likely to get wrong.

## Agent skills

### Issue tracker

Issues and specs are local markdown files under `.scratch/<NN-slug>/`. A ticket's status goes `ready-for-agent` → `in-progress` → `done`. See `docs/agents/issue-tracker.md`.

### Triage labels

The default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`, recorded as a `Status:` line in each issue file. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the root. See `docs/agents/domain.md`.
