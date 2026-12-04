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
| `main` | Changes GSL has approved for release | `terraviz` | The release site, `https://terraviz.gsl.noaa.gov`, which is public (also `https://terraviz-enu.pages.dev`, behind NOAA sign-in) |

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
2. **Into `main`.** Open a pull request from `staging` into `main`. This
   is the release. The upstream `CI` and `CodeQL` workflows run, and the
   `Release Guard / Source Branch` check confirms that the pull request
   comes from `staging` or from a `hotfix/` branch (see
   [Urgent fixes](#urgent-fixes)). One approval is required,
   and it cannot come from the last person who pushed to the pull
   request. As in step 1, it must come from a code owner when the pull
   request touches a path listed in `.github/CODEOWNERS`.
3. **Release.** After the merge, the deploy job waits for one of the
   reviewers named on the `production` environment to approve it. The
   person who started the release cannot approve it, and repository
   administrators cannot bypass the approval.

Direct pushes to `staging` and `main` are refused for everyone, including
repository administrators. Merges use merge commits only.

Only the release and an urgent fix target `main`. Every other change,
whoever writes it, goes into `staging` first and ships with the next
release. A pull request into `main` from any other branch, or from a
fork, fails the `Release Guard / Source Branch` check and is closed or
retargeted to `staging`.

## Release cadence

GSL releases to the release site every two weeks. Each two-week cycle
carries one sync from upstream (see
[Updates from upstream](#updates-from-upstream)) and one release:

1. At the start of the cycle the sync pull request brings upstream code
   into `staging`, and the test site deploys.
2. The change is verified on the test site. GSL's own changes, such as a
   configuration or documentation edit, can go into `staging` as separate
   pull requests at any time.
3. Everything on `staging` is rolled up into one release pull request
   into `main`, which then follows steps 2 and 3 above.

`staging` is released whole. If verification finds a problem that cannot
be fixed in time, or no approver is available, the release is skipped for
that cycle and the next one carries both.

## The integrator

The integrator prepares each cycle. The role is separate from the
approvers: the integrator prepares, and the approvers decide.

The integrator:

- opens the sync pull request and writes its notes;
- verifies the change on the test site;
- opens the release pull request and writes the release notes;
- merges the sync and the release once they are approved;
- confirms after the deployment that the release site serves the release
  commit, and carries out any operator actions the release notes list.

The integrator does not approve their own pull requests, and does not
approve a release deployment that they started. The role works entirely
through pull requests, so it needs the Write role on this repository and
no key, token or administrator rights. The integrator does not change
Cloudflare Access applications, zone rules or credentials.

The integrator and a backup are named by GSL, and this file will record
them once they are.

## Updates from upstream

Model A describes a scheduled job that merges upstream `main` into
`staging` on its own. GSL does not run that job. Upstream changes come in
the same way as any other change: a pull request into `staging`, pinned
to a specific upstream tag or commit, so the approvers can see what is
arriving and the `staging` gate applies to it. This pull request is the
sync. The integrator opens one sync at the start of each two-week cycle,
from a `sync/` branch in this repository, and merges upstream into it
with a sign-off (`git merge --signoff`). A sync takes upstream whole at
the pinned commit; individual upstream commits are not picked.

The consequence is that an upstream fix, a security fix included, reaches
the test site with the next sync and reaches the release site with the
next release, unless it is handled as an urgent fix (see
[Urgent fixes](#urgent-fixes)). One thing is still to be set by GSL, and
this file will record it once it is (open question 2 in
`CANONICAL_TRANSITION.md`):

- how quickly an upstream security fix must reach the release site.

The notes on the sync pull request tell the approvers what is arriving.
They give the pinned upstream commit and the previous one, summarize the
changes in each risk area listed below, and list every new migration,
setting, secret or binding, every security fix, and every merge conflict
with how it was resolved.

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

## Urgent fixes

An urgent fix is a security fix that the ISSO decides cannot wait for the
next release. It passes the same checks, approvals and deployment
approval as any release. There are two routes:

1. **An out-of-cycle sync.** This is the default. The integrator opens a
   sync pinned to the upstream commit that contains the fix, and a
   release follows as soon as it is verified. This also brings in every
   upstream commit that came before the fix.
2. **A hotfix.** When the ISSO judges the out-of-cycle sync too large to
   rush, the integrator cuts a branch named `hotfix/<short-name>` from
   `main`, cherry-picks the fix onto it with a sign-off
   (`git cherry-pick -x -s`), and opens a pull request into `main`. A
   hotfix carries the fix and nothing else.

Only the ISSO calls a hotfix. After a hotfix is released, `main` is
merged back into `staging` through a pull request, so that `staging`
contains the fix and the next release does not conflict with it.

## What the fork changes

GSL's additions are new files, so that upstream updates merge without
conflicts:

- `.github/CODEOWNERS`
- `.github/workflows/gsl-staging.yml`
- `.github/workflows/gsl-release-guard.yml`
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
