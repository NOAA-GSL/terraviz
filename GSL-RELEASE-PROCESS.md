# GSL release process for this repository

This file describes how changes reach NOAA GSL's deployments of TerraViz
from this repository (`NOAA-GSL/terraviz`), a fork of
`zyra-project/terraviz`. It is a GSL addition and is not part of the
upstream project.

## Branches

| Branch | Purpose | Deploys to |
|---|---|---|
| `staging` | Changes GSL is trying out, including updates brought in from upstream | The GSL test site |
| `main` | Changes GSL has approved for release | The GSL release site |

## How a change moves

1. **Into `staging`.** Open a pull request into `staging`. The
   `GSL Staging` workflow runs type check, unit tests, build and CodeQL.
   One approval is required; changes to workflows, Cloudflare
   configuration, migrations or dependency manifests need it from a code
   owner (`.github/CODEOWNERS`). On merge, the workflow deploys `staging`
   to the test site.
2. **Into `main`.** Open a pull request from `staging` into `main`. The
   upstream `CI` and `CodeQL` workflows run. One approval from a code
   owner is required, and it cannot come from the last person who pushed
   to the pull request.
3. **Release.** After the merge, the deploy job waits for a named
   reviewer to approve it under the `production` environment. The person
   who started the release cannot approve it.

Direct pushes to `staging` and `main` are refused for everyone, including
repository administrators. Merges use merge commits only.

## Updates from upstream

Bring upstream changes in as a pull request into `staging`, pinned to a
specific upstream commit, so the approvers can see what is arriving.
Approval is a review by risk area (workflows and credentials,
configuration, migrations, dependencies, outside connections), supported
by the automated checks. It is not a line-by-line read of upstream.

## GSL-owned files

GSL's additions are new files, so that upstream updates merge without
conflicts:

- `.github/CODEOWNERS`
- `.github/workflows/gsl-staging.yml`
- `wrangler.staging.toml`
- `GSL-RELEASE-PROCESS.md`
