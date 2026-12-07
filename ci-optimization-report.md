# CI optimization report

## Checklist

- [x] Inventory the workflows and establish a cost baseline.
- [ ] Implement change detection and runner optimizations.
- [ ] Validate the workflow files, affected paths, and local commands.
- [ ] Record the savings estimate and owner follow-up.

## Baseline inventory

The repository README describes Cloudflare previews and Conventional Commits. The checkout contains no `AGENTS.md`, dedicated CI documentation, local composite actions, or CI scripts called by the original workflows. The package exposes formatting scripts and no test script. Neither workflow runs the formatter, ESLint, TypeScript, or a test suite.

| Workflow | Triggers | Job and runner | Existing check or operation | Estimated runner time per run |
| --- | --- | --- | --- | --- |
| `cloudflare-deploy.yml` | `pull_request` and pushes to `development` | `Deploy to Cloudflare Pages` (`deploy-to-cloudflare`), `ubuntu-22.04` | Checks out the repository, sets up Node 18.14.1, installs Yarn dependencies and Wrangler, looks up or creates the existing Pages project, and publishes the `static` directory. | 1–3 minutes, mostly installs and the Cloudflare requests |
| `conventional-commits.yml` | `pull_request` and pushes to `development` | `Conventional Commits` (`conventional-commits`), `ubuntu-latest` | Uses `ubiquity/action-conventional-commits@master` to validate the last commit message supplied by the event (push) or the PR commits API response. The action sets up Node 18.14.1, clones its own repository, installs its dependencies, and starts `tsx`. | 1–2 minutes, mostly setup and install |

An unauthenticated request to `https://api.github.com/repos/ubiquity/card-issuance/actions/runs?per_page=30` returned HTTP 200 with `total_count: 0`. The cost ranges are estimates from the job steps. Both workflows already avoid feature-branch push runs. The inventory found no matrices, schedules, or draft-specific conditions.
