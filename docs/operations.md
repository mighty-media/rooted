# Operations: setting up rooted on Appwrite

License: EUPL 1.2 · For everyone who runs rooted for an organization. Why Appwrite and PostgreSQL:
[`decisions/0001`](decisions/0001-appwrite-as-backend.md),
[`decisions/0007`](decisions/0007-postgresql.md).

## 1. Appwrite and the database
- **Self-hosted (recommended):** install Appwrite as described in
  https://appwrite.io/docs/advanced/self-hosting. In the `.env` file of Appwrite set
  `_APP_DB_ADAPTER=postgresql` (the default in newer versions; **not** `mariadb` or `mongodb` – the
  engine can hardly be changed later). Database credentials (`_APP_DB_PASS` …) stay on the server
  only.
- **Appwrite Cloud (Frankfurt):** works without code changes; Appwrite chooses the engine itself.
  The raw "Managed PostgreSQL" needs a paid plan there and is not used.
- One project per environment. The test project contains only made-up data.
- State of the test project (15 Dec 2026): Appwrite Cloud, free plan, TablesDB. Creating a Managed
  PostgreSQL fails with `billing_plan_not_allowed` (a question of the plan, not of the number of
  databases).

## 2. Tables and test data
1. Create the tables and buckets as described in `appwrite.config.json` (`appwrite push tables`,
   `appwrite push buckets`; the Appwrite CLI is still waiting for approval – until then use the
   console or the Appwrite MCP). The free plan allows only **one** database per project; its ID is
   `rooted`. An extra empty database created in the console blocks the ID `rooted`.
2. Upload made-up test data – without `--write` it is only a dry run:
   ```bash
   ROOTED_ENVIRONMENT=test bun scripts/upload-test-data.ts
   ```
   To really write, set `APPWRITE_ENDPOINT`, `APPWRITE_PROJECT_ID` and `APPWRITE_API_KEY` (the key
   **of the test project**, with `rows.read` + `rows.write`) and add `--write --project=<ID>`. The
   script stops if `ROOTED_ENVIRONMENT` is not `test`, if the project ID does not match, if the
   address does not use https, if the data contains email addresses, or if the target project
   contains other organizations than the made-up ones. Rows that exist already are replaced
   (upsert). The team of an organization has the same ID as the organization; the row permissions
   come from the Rust core (`scripts/row-permissions.json`). The made-up organizations are
   `sample_org` (`scripts/test-data/sample-org.json`, uploaded) and `sample_school`; create their
   team with the same ID first.
3. A test project from before 15 Dec 2026 still has German table names. Migration 003 (removed
   after use; see the Git history before 17 Dec 2026) copies everything into the English tables.
4. Projects created before 16 Dec 2026 let every signed-in user upload into the buckets `photos`
   and `appearance` (bucket permission `create("users")`). Migration 004 removes it, so that only
   the server key can upload (#171). The key needs `tables.read`, `rows.read`, `buckets.read`,
   `buckets.write`; without `--write` it is a dry run:
   ```bash
   ROOTED_ENVIRONMENT=test bun appwrite/migrations/004-bucket-permissions.ts
   ```
   For a self-hosted installation, also turn off the **Storage** service for client access
   (console → Settings → Services) as long as the app has no upload (#42).

## 3. The app as an Appwrite Site
Framework Next.js, adapter SSR, root directory `app`, runtime **Bun 1.4**, install command
`bun install --frozen-lockfile`, build command `bun --bun run build`, scopes `databases.read`,
`tables.read`, `rows.read`, variables as in `.env.example` (`ROOTED_ENVIRONMENT=test`,
`ROOTED_ORGANIZATION_ID`, `ROOTED_DATABASE_ID`). Turn off the Site statistics.

- Appwrite builds two branches, and only when something changes in `app/` (decision 0012):
  **`main`** = live, what the owner released (address `rooted.appwrite.network`, production branch
  of the Site), and **`dev`** = dev preview for testing (address `rooted-dev.appwrite.network`).
  Set up the dev preview once: Site → Settings → Git → add `dev` to the branches that are built;
  Site → Domains → add `rooted-dev.appwrite.network` and bind it to the branch `dev`. Both run in
  the Appwrite **test project**. Every version takes about 160 MB (the free plan has 2 GB); the
  Function `cleanup` keeps the newest of `main` and `dev`.
- Appwrite does not wait for GitHub checks. So protect both branches in GitHub with **rulesets**
  (*Settings → Rules → Rulesets*): `dev` – pull request required, no deletion, no force push,
  linear history, merge method squash only, required status check **approval**; `main` – pull
  request required, no deletion, no force push, merge method **merge commit only**, required status
  check **approval**. `dev` is the default branch. The exact settings are in the pull request of #223.
- **Prerequisite for the release pull request:** GitHub Actions must be allowed to create pull
  requests (*Settings → Actions → General → Workflow permissions → "Allow GitHub Actions to create
  and approve pull requests"*; by command:
  `gh api -X PUT repos/OWNER/REPO/actions/permissions/workflow -F can_approve_pull_request_reviews=true -f default_workflow_permissions=read`).
  Without it `release-pr.yml` fails and there is no release pull request.
- `next.config.ts` must not import anything from `src/` (the Site starts only with `.next` and this
  file; otherwise error 502).
- **Fewer deployments with path filters** (Appwrite → Settings → Git → Build triggers): Site `app/**`,
  Function `changes` `functions/changes/**` and `core/**`, Function `cleanup` `functions/cleanup/**`.
  A single push can skip Appwrite with `[skip appwrite]` in the commit message.

**Live check** after every publication (the workflow "Check live", `.github/workflows/check-live.yml`,
does this by itself for `main`; a newer push cancels an older check). On failure it comments on the
one open issue "Live check failed" (it opens it only if none is open); the next passing check closes
it. By hand:
```bash
ROOTED_SITE_URL=https://rooted.appwrite.network bun scripts/check-live.ts
```
It only fetches public pages (start page, sign-in, `/status`, environment "test") and waits up to
4 minutes for the deployment.

## 4. Functions (Rust 1.83)
Appwrite only offers Rust 1.83 and builds a Function only from its own folder. Both Functions are
built through the Git connection to `main` (root folder empty, entry point `src/lib.rs`). By hand it
works too: `bun scripts/package-function.ts <name>` and upload `dist/functions/<name>/`.

| Function | Execute access | Scopes | Trigger |
|---|---|---|---|
| `changes` – the one way to write; also `/create-organization` (only label `operator`) | Users | `rows.read`, `rows.write`, `teams.read`, `teams.write`, `users.read` | – |
| `cleanup` – keeps only the 5 newest deployments per Site/Function; active ones, running builds and the newest of `main`/`dev` stay | nobody | `sites.read`, `sites.write`, `functions.read`, `functions.write` | event `sites.*.deployments.*.create` and interval 60 minutes (free plan: no cron); **plus** the GitHub workflow `cleanup.yml` (see section 6), because Appwrite did not start it by itself in the test project |

Variable for `changes`: `ROOTED_DATABASE_ID` (default `rooted`). Number and branches for `cleanup`:
`KEEP` and `PROTECTED_BRANCHES` in `functions/cleanup/src/logic.rs`. Background: when the storage is
full, Appwrite blocks API access for the whole project.

**Build command `changes`:**
`sed -e 's#\.\./\.\./core#core#' -e 's#^name = "rooted-changes"#name = "handler"#' functions/changes/Cargo.toml > Cargo.toml.new && mv Cargo.toml.new Cargo.toml && rm -rf src && cp -r functions/changes/src src && rm -rf app core-wasm docs scripts dist target appwrite functions core/tests Cargo.lock`

**Build command `cleanup`:**
`sed -e 's#^name = "rooted-cleanup"#name = "handler"#' functions/cleanup/Cargo.toml > Cargo.toml.new && mv Cargo.toml.new Cargo.toml && rm -rf src && cp -r functions/cleanup/src src && rm -rf app core-wasm core docs scripts dist target appwrite functions Cargo.lock`

Without `Cargo.lock`, the build picks fresh versions of the indirect dependencies (the direct ones
are pinned exactly).

## 5. Harden sign-in (Appwrite console → Auth)
- Block common passwords; passwords must not contain the name or email; the last 5 cannot be used
  again.
- Session length 7 days, at most 5 sessions per user; changing the password ends all sessions.
- Only "email and password" (plus invitations) on; anonymous, phone, magic URL and email code off.
- "Membership privacy" on (members do not see the email addresses of others).
- Who may create organizations: label `operator` on the user account (console → Auth → Users).
- **No self-registration:** set Auth → Security → "Users limit" to the number of existing users, so
  that strangers cannot sign up; new people come only by invitation (#170).
- **No teams from the browser:** turn off the services **Teams** and **GraphQL** for client access
  (Settings → Services). The app and the Function use them only with the server key. Otherwise a
  signed-in user could make a team with the ID of a deleted organization. As a second guard, the
  Function `changes` refuses a team that is newer than its organization row (#170).
- Deleting an organization: Appwrite does **not** delete the rows of a deleted team. Delete the rows
  (all tables with this `organization_id`) together with the team.
- Still open: two-factor sign-in for admins (#64).

## 6. GitHub
- AI review (`.github/workflows/review.yml`): optional secrets `MH_AI_REVIEW_GITHUB_TOKEN` (GitHub
  Models: a fine-grained personal access token with only "Models: read", free quota of a personal
  account; it can be an organization secret), `GROQ_API_KEY` (free key from console.groq.com) and
  `ANTHROPIC_API_KEY` (Claude); a reviewer without its key is skipped. Optional repository
  variables `GITHUB_MODELS_MODEL` and `GROQ_MODEL` change the model. The free reviewers never block
  when they fail technically. It sends the changes of a code pull request to Microsoft (GitHub
  Models), Groq and Anthropic (security-relevant changes), all USA. Google Gemini was removed on
  17 Dec 2026 (it needs payment data). If you do not want this, delete the file – the approval
  check works without it. The free reviewers see at most 16 kB of the diff (measured against the
  merge base with the base branch); for a bigger code diff Claude must review, otherwise the check is red and
  a person reviews (#200). Groq gets one retry after 60 s on HTTP 429 (rate limit). The review
  rules, agent settings and helper scripts always come from `main`, never from the pull request (#168).
- Branch cleanup (`.github/workflows/branch-cleanup.yml`, weekly and by hand): deletes branches
  whose last commit is older than 3 days and that have no open pull request, when they are
  `claude/*` branches with a closed or merged pull request, or have no commit that `main` lacks.
  `main` and `dev` are never touched; every deleted branch is listed in the run's log. It uses only the
  built-in token (`contents: write`). A deleted branch can be restored from its pull request page.
- Release pull request (`.github/workflows/release-pr.yml`, decision 0012): after every push to
  `dev` it opens or updates the one pull request "Release: dev → main". The owner merges it with
  "Create a merge commit"; that is the release. Optional repository variable `ROOTED_DEV_SITE_URL`
  changes the dev preview address in its text. Only the built-in token (`pull-requests: write`).
  `release-source.yml` fails every pull request into `main` that does not come from `dev`; it runs
  in the version of `main` (`pull_request_target`, no checkout, no permissions).
- Platform tests (`.github/workflows/platforms.yml`): core and app tests on Linux, Windows and
  macOS, weekly, by hand and for release tags (#183). Not a required check.
- Cleanup (`.github/workflows/cleanup.yml`): starts the Function `cleanup` after every push to `main`
  or `dev` and every 6 hours. In the Appwrite console create an API key with **only** the scope `execution.write`
  and store it as the secret `APPWRITE_CLEANUP_KEY`; set the variable `APPWRITE_PROJECT_ID` (and
  `APPWRITE_ENDPOINT` if you do not use Appwrite Cloud). Without them it is skipped. Why: in the
  free Appwrite Cloud plan neither the event nor the interval started the Function (16 Dec 2026).
- `.claude/settings.json` allows Claude Code all Appwrite MCP calls without asking (there is only a
  test project). **If you connect a live database, remove this permission.**
