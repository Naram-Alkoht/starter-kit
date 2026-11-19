### project rules and workflow


- Terms: `GLOSSARY.md`. Decisions: `docs/adr/`.
- How Naram works day to day (sessions, "next", reviews, commits): `docs/workflow.md`. When the workflow changes, update that file too.

### Laravel Boost 

- Laravel Boost generates `AGENTS.md`, `.mcp.json`, `.codex/config.toml` and its skills (`.claude/skills/`, `.agents/skills/`). `AGENTS.md` holds its guidelines for both Claude Code and Codex.Boost owns these files; `boost:update` rewrites them, so never edit them by hand.
- **rules go in `.ai/guidelines/CUSTOM.md`**, never in this file and never in `AGENTS.md` (Boost overwrites it).

## What's next

When Naram says "next", "what's next" or "continue", work out the next step yourself. Don't ask him which feature or ticket comes next.

1. **Unfinished ticket?** Run `git status`. If there are uncommitted changes, or a ticket has `Status: in-progress`, say which ticket it is and stop. It has to be reviewed and committed first.
2. **Next ticket.** In `.scratch/*/issues/`, take the open tickets whose `Blocked by` tickets are all `done`. Pick the one in the earliest feature in the build plan's order, lowest number first. Then:
   - state its title and path;
   - set its `Status: in-progress`;
   - build it with `/tdd`;
   - stop once its tests pass, and give Naram the manual test steps (see "Manual test steps"), so he can get the review. **Don't commit.**

   If this session has already built another ticket, tell Naram to `/clear` and say "next" again.
3. **No open tickets: next feature.** Take the first feature in the build plan's order that has no `.scratch/<feature>/spec.md`. Say which feature it is and what's still open for it.
   - Open questions: grill on them (the `grilling` and `domain-modeling` skills).
   - Nothing open: tell Naram to run `/mattpocock-skills:to-spec`, then `/mattpocock-skills:to-tickets`.
4. **No build order yet** (the plan hasn't been revised): the next step is the project-wide `/mattpocock-skills:grill-with-docs`. Say so.

When Naram asks for a ticket's commit, set its `Status: done` in that same commit.

## Writing tests

Write the smallest set of tests that shows the app works and reaches the coverage minimum `composer test`. 

- One test for each behavior or decision. Don't add a second test that catches the same defect.
- Cases that differ only in their input go in one test (a dataset or several `expect()`s), not one test each.
- Don't test framework behavior or repeat a declaration's text. Test what this project configures through what it does.

## Manual test steps

When any ticket is finished,  and before Naram commits, give him numbered steps to test it by hand: where to go (URL, screen or command), what to enter or tap, and what he should see at each step. Include the main flow and the error case the ticket is most likely to get wrong.


## Agent skills

### Issue tracker

Issues and specs are local markdown files under `.scratch/<feature>/`. A ticket's status goes `ready-for-agent` → `in-progress` → `done`. See `docs/agents/issue-tracker.md`.

### Triage labels

The default labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`, recorded as a `Status:` line in each issue file. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: one `GLOSSARY.md` and `docs/adr/` at the root. See `docs/agents/domain.md`.
