# AGENTS.md

Shared reusable GitHub Actions workflows for the CruGlobal-AI AppBuilder (AB) stack.

- Copied from the AB subset of `CruGlobal/.github`. Cru-wide infra workflows (ECS, Cloud Run, Lambda deploys) are left out on purpose. AI forks must never deploy into Cru infrastructure.
- Callers use `CruGlobal-AI/ab-workflows/.github/workflows/<name>.yml@main`.
- Images go to GHCR: `ghcr.io/cruglobal-ai/<image>`. `docker-build.yml` needs the calling job to grant `permissions: { contents: read, packages: write }` (org default token is read-only).
- Cross-repo auth uses the `cruglobal-ai-ab-ci` GitHub App. Org secrets: `DS_GH_APP_ID`, `DS_GH_APP_PK`.
- Most workflows use `github.repository_owner`, so they work in any org. Avoid hardcoding `CruGlobal` or `CruGlobal-AI`.

## Changes from upstream
- `docker-build.yml`: Docker Hub replaced with GHCR via `GITHUB_TOKEN`; Docker Hub secrets removed; optional `image` input; sets `org.opencontainers.image.source` so the package links to its repo.
  GHA layer cache per image. Builds arm64 (plus SBOM / provenance) only when `tags` include `master` or `develop`;
  other builds are amd64 only. Override with the `platforms` input.
- `cypress-e2e-tests.yml`: uses `CruGlobal-AI/ab-install-action@v1`. Also serves repos that used to keep their own copy
  (ab_runtime, platform web, PWA, plugins) through inputs: `config` (spec set), `runtime`, `folder`, `port`,
  `checkout_path`, `build_web` + `web_branches` (webpack into `ab_service_web`, matrix), `app_id` / `app_secret`.
  Speedups: background image pre-pull from ab_runtime `version.json`, cache of `~/.npm` + Cypress binary +
  `node_modules/.cache`, readiness wait instead of sleeps, `timeout_minutes`, `cancel_in_progress`.
  On `pull_request`, `build_web` runs only the first `web_branches` entry.
  With no inputs it behaves as before (folder `AppBuilder`, port 80, `test:e2e:app`).
- `dispatch-update.yml`: optional `service` input, for repos whose name doesn't map to their ab_runtime
  `version.json` key (eg `ab-mcp-server` → `mcp_server`).
- `.github/actions/match-branch`: on an open PR, finds a branch with the PR's branch name in other repos and
  outputs `refs` (JSON `{repo: branch}`). `cypress-e2e-tests.yml` uses it for `kitchensink_app` when
  `kitchensink_ref` is empty; class_core's E2E uses it for `ab_platform_web`, `appbuilder_platform_service`
  and `kitchensink_app`. Skips pushes, merged PRs and shared names (master, main, develop, v2, importOnly).

## Dependabot policy
- `dependabot/render.sh` is the one source for every AB repo's `.github/dependabot.yml`. Don't hand-edit those files in the repos.
- To change the policy: edit `render.sh`, run `dependabot/sync.sh` (dry run), then `dependabot/sync.sh --apply`. Add new repos to `dependabot/repos.txt`.
- Keep `@digiserve/ab-utils` out of groups and cooldown: `dependabot-merge.yml` auto-merges any Dependabot PR that contains it.
