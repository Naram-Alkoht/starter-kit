# New client project: kickoff




## Step 1: Collect the materials

1. Ask Naram three things, unless his message already says them:
   - the client's name;
   - a working app name: Arabic and/or English, plus an ASCII PascalCase folder name, e.g. `MorabbiDawajen`;
   - the path to the materials.
2. Create `C:\Users\Naram\Projects\<FolderName>\` and run `git init -b main` in it. Keep it out of OneDrive and out of `C:\Users\Naram\Herd`.
3. Copy the materials into `docs/requirements/client-materials/`. Leave the originals where they are.
4. Read every file:
   - MD, PDF, text: read in full.
   - Images and screenshots: look at each one.
   - Video: extract key frames and an audio transcript if `ffmpeg` and `whisper` are installed. Otherwise ask Naram for a transcript, or for the minutes that matter.
   - Audio: transcribe it the same way.
   - A reference app (APK/IPA): record what it is. Extract content from it later, only if the grill decides the project reuses that content.
5. Write `docs/requirements/materials-index.md`: one line per file, saying what it is and what it tells you about the job.

**Done when** every client file is in `client-materials/` and has its line in `materials-index.md`.

## Step 2: Grill Naram on the job

Run the `grilling` skill over `materials-index.md` and the materials. Work the whole frontier in rounds. Defaults to propose, all to be confirmed:

| Topic | Default to propose |
|---|---|
| Users and the core job | from the materials |
| Platforms | Android + iOS app, plus a web admin panel |
| Stack | Laravel 13 + Filament + MySQL backend; one Flutter app for Android and iOS |
| Login | phone + code by WhatsApp, a test code in local, a review phone and code for the stores (from `C:\Users\Naram\Herd\SperelyBackend`) |
| Language, direction, currency, time zone | from the client's country |
| Money in the app | ask: payments, subscriptions, ads |
| Connectivity | online-only |
| Store accounts and publisher | ask whose accounts. Bundle ID `com.naram.<slug>` |
| Hosting | ask. If it's a shared host with a fixed `public_html`, use the template's `docs/deployment.md` |
| Design | from scratch. Ask whether the client's mockups or reference app are design input or only feature hints |
| Reuse from Naram's projects | look through `C:\Users\Naram\Herd\*` for login, subscriptions, region lists and settings, and propose matches |

Questions only the client can answer are marked **client**, and the grill moves on.

Then write `docs/requirements/<FolderName>-Requirements-Report.md`, with the same section structure as the template's `docs/requirements/Poultry-App-Requirements-Report.md`:
- the app's purpose and users;
- functional requirements `FR-n`;
- a decisions table `D-n`, which overrides everything else in the report;
- the open client questions.

**Done when** every frontier question is answered or marked client, and Naram has confirmed the report.

## Step 3: Questions for the client

If any questions are marked **client**, tell Naram to run `/mattpocock-skills:to-questionnaire` on that list. Move on without waiting for the client's answers.

**Done when** Naram has the questionnaire, or there are no client questions.

## Step 4: Structure and rules

Copy these from the template into the new repo. "Rename" means replacing every project-specific name: `MorabbiDawajen`, `morabbi`, `morabbi-dawajen`, `مربي دواجن`, poultry terms, and the template's report and plan file names.

| File | What to do |
|---|---|
| `CLAUDE.md`, `AGENTS.md` | Copy as they are (pointers to `GENERAL.md`). |
| `GENERAL.md` | Copy and rename. Rewrite for this project the top bullets (spec, build plan, reference content) and the "Where this app differs from SperelyApp" list (languages, platforms, brand). Keep these sections: Layout with Laravel Boost and its one-time check, What's next, Testing the app on the emulator, **Writing tests**, **Manual test steps**, Deployment, GitHub Actions: backend only, Agent skills. Writing tests means: the smallest set of tests that shows the app works and reaches the coverage minimum, for `backend/` and `mobile/`; one test per behavior or decision, no second test for the same defect; cases that differ only in their input go in one test (a dataset or several `expect()`s); no tests of framework behavior or of a declaration's text. Manual test steps means: after every finished ticket or feature (admin panel, API or app), the agent gives Naram numbered steps to test it by hand. In "Testing the app on the emulator", rewrite the last paragraph (design approval, D-15) to fit this client's design decision. Drop any section whose part of the stack this project doesn't have, e.g. GitHub Actions: backend only when there's no backend. |
| `backend/.ai/guidelines/custom.md`, `backend/database/seeders/Images/UnsplashImages.php` | See "Backend files" below. |
| `.claude/settings.json` | Copy as it is (turns superpowers off for the project). |
| `docs/agents/issue-tracker.md`, `triage-labels.md`, `domain.md` | Copy as they are. |
| `docs/deployment.md` | Copy and rename only if hosting is a shared host with a fixed `public_html`. Otherwise ask Naram how this project deploys and write that instead. |
| `docs/workflow.md` | Copy and rename. In "One-time steps", keep only the rows that apply. |
| `.gitignore` | Copy, then add the client's binaries: video, audio, APK/IPA. Transcripts and frames are committed. |

`GENERAL.md`'s "Build plan" bullet points to `docs/<FolderName>-Build-Plan.md`. That file doesn't exist yet: the grill in step 6 creates it.

### Backend files (once)

Naram creates `backend/` himself. If it doesn't exist yet, skip this part and tell him: "When `backend/` is ready, say: Read the kickoff file and do Backend files." Do it once, when `backend/` exists:

1. **`backend/.ai/guidelines/custom.md`:** copy `C:\Users\Naram\Projects\MorabbiDawajen\backend\.ai\guidelines\custom.md`, rename it, and rewrite the production data examples in its "Seeders and factories" section for this project. It holds the backend-only rules: every model has a factory and a seeder; `ProductionSeeder` (real data, safe on the server) and `DemoSeeder` (all models, for test data); Unsplash images downloaded once into a local cache, then reused on every `migrate:fresh --seed`. Backend-only rules never go in `GENERAL.md` or `backend/AGENTS.md` (Boost overwrites it).
2. **`backend/database/seeders/Images/UnsplashImages.php`:** create it with exactly this code. Don't write this code, or how to create the class, into any of the project's MD files.
   ```php
   <?php

   declare(strict_types=1);

   namespace Database\Seeders\Images;

   use Illuminate\Support\Facades\Http;
   use Illuminate\Support\Facades\Storage;

   final class UnsplashImages
   {
       /**
        * The local file of an Unsplash photo. The first call downloads it into
        * `storage/app/private/seed-images/` (not in git); every later call, and
        * every later seed run, uses that file. Seeders add it to the media
        * library with `preservingOriginal()`, so the cache stays.
        */
       public function path(string $id): string
       {
           $disk = Storage::disk('local');
           $file = "seed-images/{$id}.jpg";

           if (! $disk->exists($file)) {
               $disk->put($file, Http::retry(3, 1000)->get("https://images.unsplash.com/photo-{$id}?w=1200&q=80")->throw()->body());
           }

           return $disk->path($file);
       }
   }
   ```
3. **`backend/.gitignore`:** apply Naram's rules for every project (the same as `C:\Users\Naram\Herd\SperelyBackend\.gitignore`):
   - **Remove `/public/build`.** The built front-end assets are committed, because the shared host needs them and doesn't build them.
   - **Laravel Boost's files stay out of git**, because each machine generates them. Make sure all of these lines are there: `/.agents`, `/.amp`, `/.claude`, `/.codex`, `/.cursor`, `/.factory`, `/.grok`, `/.junie`, `/.kiro`, `/.pi`, `/.mcp.json`, `/AGENTS.md`, `/CLAUDE.md`, `/boost.json`, `/opencode.json`, `/opencode.jsonc`. `.ai/guidelines/CUSTOM.md` is Naram's and stays in git.
   - **Add this block at the end:**
     ```
     # Project exclude paths
     /storage/app/*
     # storage/app/public keeps its own .gitignore, so files the client provides (e.g. a logo) can be committed.
     !/storage/app/public/
     /storage/rector-cache/
     /storage/media-library/
     /tmp/
     ```
   - **Never ignore the whole `/bootstrap/cache/` or `/storage/framework/` folder** (Sperely's `.gitignore` does). Laravel's placeholder `.gitignore` files in them already keep their contents out of git. Without the placeholders, a fresh clone has no such folders, so `composer install` and every page fail.
   - **Build before you commit:** because `public/build` is committed, Naram runs the front-end build before each commit that changes CSS or JS. Otherwise the server gets old assets.
4. In `backend/`, run `php artisan boost:update`, so Boost copies `custom.md` into `backend/AGENTS.md`. Check that `backend/AGENTS.md` now has the "Seeders and factories" section.

**Done when:**
- every file in the table exists in the new repo, except the backend files when `backend/` doesn't exist yet;
- `grep -rniE "morabbi|poultry|دواجن"` over the new repo, excluding `docs/requirements/`, finds nothing.

## Step 5: First commit and GitHub

1. Run `git status`. Check that no client video, audio or APK is staged.
2. Ask Naram once: "Commit and push to a new private repo `Naram-Alkoht/<slug>`?"
3. On yes:
   ```bash
   git add -A && git commit -m "Add client materials, requirements report and project rules"
   gh repo create Naram-Alkoht/<slug> --private --source . --remote origin --push
   ```
   Add the commit attribution lines this session requires.

**Done when** `gh repo view --json visibility` says `PRIVATE`, and `git status -sb` shows `main` level with `origin/main`.

## Step 6: Hand off to the project grill

Give Naram this, then stop:

1. Open a **new** Claude Code session in `C:\Users\Naram\Projects\<FolderName>`. That's where the project's settings load: superpowers off, `CLAUDE.md` → `GENERAL.md`. The grill, the spec and the tickets then share one fresh session.
2. Paste:
   ```
   /mattpocock-skills:grill-with-docs
   Grill me on the whole project. Sources: docs/requirements/<FolderName>-Requirements-Report.md
   (its D-n decisions win) and docs/requirements/materials-index.md.
   Goals: GLOSSARY.md, ADRs for hard-to-reverse decisions, and docs/<FolderName>-Build-Plan.md:
   features in build order as vertical slices (backend + app together), each with acceptance tests.
   Stay at project level; leave per-feature detail for later.
   ```
3. In that same session: `/mattpocock-skills:to-spec` → `/mattpocock-skills:to-tickets` for the first feature. Then follow `docs/workflow.md`: say "next" → Codex review → fixes → "commit" → `/clear` → "next".

**Done when** Naram has the three hand-off steps.
