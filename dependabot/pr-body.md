Rolls out the shared Dependabot policy from `CruGlobal-AI/ab-workflows` (`dependabot/`). Part of the package security work tracked in `CruGlobal/global-hr-update` issue 494.

**What changes**
- Dependabot now watches **all** npm deps, not only `@digiserve/ab-utils`.
- A new release has to be **7 days old** (14 for majors) before Dependabot proposes it. Most hijacked npm releases are caught and pulled inside that window. Security updates skip the wait.
- Minor and patch bumps come in **one grouped PR**. Majors get their own PRs.
- `@digiserve/ab-utils` is unchanged: no wait, its own PR, so the `dependabot-merge.yml` auto-merge still only merges ab-utils bumps.
- npm PRs are labeled `patch` (merging ships a rebuilt image). GitHub Actions bumps are grouped weekly and labeled `skip-release`.

**Don't edit this file here.** Change `dependabot/render.sh` in ab-workflows and run `dependabot/sync.sh --apply`.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
