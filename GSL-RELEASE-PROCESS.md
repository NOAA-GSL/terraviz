# GSL release process for this repository

This file describes how changes reach NOAA GSL's deployments of TerraViz
from this repository (`NOAA-GSL/terraviz`), a fork of
`zyra-project/terraviz`. It is a GSL addition and is not part of the
upstream project.

It follows Model A in
[`CANONICAL_TRANSITION.md`](CANONICAL_TRANSITION.md): upstream stays
canonical, the fork carries configuration only, `staging` goes to a test
site, and nothing reaches `main` without a reviewed pull request. Where
this file is stricter or more specific than that document, the
differences are called out below.

## Branches

| Branch | Purpose | Cloudflare Pages project | Deploys to |
|---|---|---|---|
| `staging` | Changes GSL is trying out, including updates brought in from upstream | `terraviz-staging` | The test site, `https://terraviz.test.gsl.noaa.gov` (also `https://terraviz-staging.pages.dev`), behind NOAA sign-in |
| `main` | Changes GSL has approved for release | `terraviz` | The release site. Planned hostname `terraviz.gsl.noaa.gov`; until that exists, `https://terraviz-enu.pages.dev`, behind NOAA sign-in |

Each project has its own database, key-value stores and search index, so
testing does not touch release data. GitHub Actions is the only deploy
path; Cloudflare's own Git-triggered builds are switched off on both
projects.

### What the test site is for

The test site is for viewing and verifying: it shows that a change
builds, deploys and displays correctly against a copy of the release
catalog before it goes to `main`. It deliberately holds no storage keys,
no GitHub dispatch token and no analytics token, so three things do not
work there and cannot be tested there:

- uploading assets from the publisher portal;
- starting workflow runs or transcodes;
- the analytics export.

This is by design. The test site reads its media from the release
bucket, and the workflows always report to the release site, so giving
the test site those credentials would let a test action change release
data. Changes to uploads, workflows or the analytics export are reviewed
in the pull request and checked on the release site after deployment.

## How a change moves

Every commit needs a DCO sign-off (`git commit -s`). The `DCO` check is
required on both branches.

1. **Into `staging`.** Open a pull request into `staging`. The
   `GSL Staging` workflow runs type check, unit tests, build and CodeQL.
   One approval is required. A change to a path listed in
   `.github/CODEOWNERS` (workflows, Cloudflare configuration, headers and
   routing, migrations, dependency manifests) needs that approval from a
   code owner. On merge, the workflow deploys `staging` to the test site.
2. **Into `main`.** Open a pull request from `staging` into `main`. The
   upstream `CI` and `CodeQL` workflows run. One approval is required,
   and it cannot come from the last person who pushed to the pull
   request. As in step 1, it must come from a code owner when the pull
   request touches a path listed in `.github/CODEOWNERS`.
3. **Release.** After the merge, the deploy job waits for one of the
   reviewers named on the `production` environment to approve it. The
   person who started the release cannot approve it, and repository
   administrators cannot bypass the approval.

Direct pushes to `staging` and `main` are refused for everyone, including
repository administrators. Merges use merge commits only.

## Updates from upstream

Model A describes a scheduled job that merges upstream `main` into
`staging` on its own. GSL does not run that job. Upstream changes come in
the same way as any other change: a pull request into `staging`, pinned
to a specific upstream tag or commit, so the approvers can see what is
arriving and the `staging` gate applies to it.

The consequence is that an upstream fix, a security fix included, reaches
the test site only when someone opens that pull request, and reaches the
release site only after steps 2 and 3. Two things are therefore still to
be set by GSL, and this file will record them once they are (open
questions 1 and 2 in `CANONICAL_TRANSITION.md`):

- who opens the sync pull request, and how often;
- how quickly an upstream security fix must reach the release site.

Review of a sync is by risk area, supported by the automated checks. It
is not a line-by-line read of upstream. It covers:

- workflows and credentials, configuration, migrations, dependencies and
  outside connections in the upstream diff;
- the entries in [`CHANGELOG.md`](CHANGELOG.md) since the last sync, for
  anything the operator has to do (a setting to change, a query to run, a
  redeploy);
- the results of the checks and security scans;
- a walk through the test site after `staging` deploys;
- after a security fix, that no older Cloudflare Pages deployment that
  predates the fix is still reachable.

## What the fork changes

GSL's additions are new files, so that upstream updates merge without
conflicts:

- `.github/CODEOWNERS`
- `.github/workflows/gsl-staging.yml`
- `wrangler.staging.toml`
- `GSL-RELEASE-PROCESS.md`

One upstream file is edited on purpose: `wrangler.toml`, which holds
GSL's Cloudflare resource IDs for the release site. Expect it to conflict
whenever upstream changes it. When resolving, keep GSL's IDs and take
upstream's other changes. `scripts/lib/setup/wrangler-toml.test.ts`
carries a fork-only test that fails if a sync puts upstream's IDs back.

No other difference from upstream is intended. The fork carries
configuration, not code changes; a fix GSL needs goes upstream as a pull
request.
