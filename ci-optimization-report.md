# CI optimization report

## Checklist

- [x] Inventory the workflows and establish a cost baseline.
- [x] Implement change detection and runner optimizations.
- [x] Validate the workflow files, affected paths, and local commands.
- [x] Record the savings estimate and owner follow-up.

## Baseline inventory

The repository README describes Cloudflare previews and Conventional Commits. The checkout contains no `AGENTS.md`, dedicated CI documentation, local composite actions, or CI scripts called by the original workflows. The package exposes formatting scripts and no test script. Neither workflow runs the formatter, ESLint, TypeScript, or a test suite.

| Workflow | Triggers | Job and runner | Existing check or operation | Estimated runner time per run |
| --- | --- | --- | --- | --- |
| `cloudflare-deploy.yml` | `pull_request` and pushes to `development` | `Deploy to Cloudflare Pages` (`deploy-to-cloudflare`), `ubuntu-22.04` | Checks out the repository, sets up Node 18.14.1, installs Yarn dependencies and Wrangler, looks up or creates the existing Pages project, and publishes the `static` directory. | 1–3 minutes, mostly installs and the Cloudflare requests |
| `conventional-commits.yml` | `pull_request` and pushes to `development` | `Conventional Commits` (`conventional-commits`), `ubuntu-latest` | Uses `ubiquity/action-conventional-commits@master` to validate the last commit message supplied by the event (push) or the PR commits API response. The action sets up Node 18.14.1, clones its own repository, installs its dependencies, and starts `tsx`. | 1–2 minutes, mostly setup and install |

An unauthenticated request to `https://api.github.com/repos/ubiquity/card-issuance/actions/runs?per_page=30` returned HTTP 200 with `total_count: 0`. The cost ranges are estimates from the job steps. Both workflows already avoid feature-branch push runs. The inventory found no matrices, schedules, or draft-specific conditions.

## Implemented changes

- Every PR still starts both workflows. `Detect deployment changes` compares the PR head with its merge base and push ranges with the event's previous tip. It skips `Deploy to Cloudflare Pages` for root Markdown, the PR template, the named research attachments, and the unused template entry point `index.ts`. Assets in `static/`, workflows, actions, configuration, dependency manifests, lockfiles, and any other paths trigger deployment. Rename endpoints are considered independently. An unavailable comparison runs deployment.
- Deployment concurrency applies to the publish job, with a separate group per PR or production ref and `cancel-in-progress: false`. The publish job uses a shallow checkout and caches Yarn's package downloads by `yarn.lock`. Both checkouts discard credentials. The existing Yarn and Wrangler install commands, project selection, production branch, and `static` publish directory are preserved.
- `Conventional Commits` runs for each PR and `development` push. The job uses the runner's Node and preserves the upstream action's accepted types, exceptions, normalization, and commit selection, including the last commit on the first PR response page. PR API errors surface as job errors. The job no longer needs a checkout, a separate Node setup, a clone of the action, or its dependency install. Superseded runs are cancelled per PR or branch. [Upstream action at the inspected revision](https://github.com/ubiquity/action-conventional-commits/tree/b35d0804a7c274a295a55ae4c388429d1f1a7fce/src)
- Job timeouts are 3 minutes for Conventional Commits, 5 minutes for change detection, and 15 minutes for deployment. These allow for runner startup and network variability given the estimated durations. Checkout and Node setup use full SHAs from the official action repositories.

## Validation

| Example PR change set | Detect deployment changes | Deploy to Cloudflare Pages | Conventional Commits |
| --- | --- | --- | --- |
| Docs only (`README.md`, `questionnaire-1-huuray.md`) | Runs | Skipped | Runs |
| Static site source (`static/index.html`) | Runs | Runs | Runs |
| Workflow file (`.github/workflows/cloudflare-deploy.yml`) | Runs | Runs | Runs |
| Root TypeScript template only (`index.ts`) | Runs | Skipped | Runs |

- Installed `actionlint` 1.7.12 from its official release and verified the archive checksum. `actionlint -color=false .github/workflows/cloudflare-deploy.yml .github/workflows/conventional-commits.yml` exited 0 with no output. PyYAML 6.0.3 also parsed both files and confirmed the PR triggers and `development` push filters. [Official actionlint release](https://github.com/rhysd/actionlint/releases/tag/v1.7.12)
- Ran the workflow's Bash change detector against 15 scenarios in a temporary Git repository. All passed. They covered docs, static assets, workflow files, toolchains, lockfiles, unknown paths, renames across excluded paths, missing or identical refs, and a PR whose base advanced independently.
- Ran the workflow's Node commit validator against 83 messages and got the same results as the upstream validator. The empty push fixture and PR API fixtures for valid, invalid, empty, and HTTP error responses passed. The validator also passed on the public PR #42 commits response.
- Ran the Cloudflare shell step with a mock Wrangler. It selected the existing project or created it with `development` as the production branch, then passed `static` and `card-issuance` to `wrangler pages publish` in both cases. No live deployment was attempted.
- Tested the existing deployment toolchain separately. On Node 18.14.1 with Yarn Classic 1.22.22, `yarn cache dir` succeeded and `yarn install` failed because `package.json` requires Node 20.3.0 or newer. `npm install -g wrangler` installed Wrangler 4.171.1 with engine warnings, and `wrangler --version` exited 1 because that version requires Node 22.12.0 or newer. These failures affect the original deployment configuration too.

## Estimated savings and owner follow-up

- **Typical docs-only PR** saves an estimated **1.4–4.8 Linux runner minutes** per run when the original deployment would have completed. This uses the baseline's 1–3 minutes for deployment and 1–2 minutes for Conventional Commits, less an estimated 5–15 seconds for the detector and 5–20 seconds for the streamlined commit check. Concurrent-run cancellation, cache hits, repeat pushes, and production runs are excluded from this estimate.
- **A month with historical PR activity** saves an estimated **3–10 Linux runner minutes** at the same baseline. Eleven of the 13 public PRs would have skipped deployment, and they were opened across six active months. The estimate also includes the smaller net savings from streamlined commit checking on the two PRs that would still deploy. Months with no PR activity contribute zero PR savings. If the existing Node mismatch ends the deploy job early, savings will be lower and the detector can offset the time saved by skipping that early failure. These are runner-time estimates. Standard Linux runners on public GitHub repositories are free. [Public PR history](https://github.com/ubiquity/card-issuance/pulls?q=is%3Apr) · [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
- **Owner follow-up** requires no branch protection, secret, or repository settings changes for this optimization. The existing `Deploy to Cloudflare Pages` and `Conventional Commits` check names and job IDs are preserved. A separate deployment toolchain update is needed for successful publishing with current Wrangler and the project's declared Node engine.
