## Why

The `Ansible Lint` check runs `ansible/ansible-lint-action@v6.16.0` on a GitHub-hosted runner, which
installs `requirements.yml` from Ansible Galaxy. Galaxy has answered `503 Service Unavailable` for
days, so the lint cannot run, and a real lint failure would look the same as the outage. The
collection is also unpinned (`community.general` floats), so two runs can lint against different
versions. Every pipeline of the owner's repositories is meant to run on the cluster's own runners.

## What Changes

- The `build` job (check name `Ansible Lint`, unchanged) no longer uses the action. It installs the
  pinned `ansible-core` and `ansible-lint` from a new `requirements.txt`, installs the collections of
  `requirements.yml` into a gitignored `collections/` directory (the `collections_path` of a new
  `ansible.cfg`), and runs `ansible-lint --offline` at the configured `production` profile.
- `community.general` is pinned to 12.2.0 in `requirements.yml`.
- Collections come from Galaxy first. When Galaxy fails, each comes from its GitHub repository at the
  commit of its release tag, listed in a new `.github/scripts/install-collections.sh`. Every run checks
  that this list carries the pinned versions and that the installed versions equal them.
- `.ansible-lint` excludes `collections/` so the installed collections are not linted.
- Every job runs on `runs-on: yakir`; `.github/actionlint.yaml` declares the label.
- OpenSpec is initialised and the shared `openspec-archive` workflow is added (it runs on `yakir`).

## Capabilities

### New Capabilities
- `ci-lint`: how the role is linted in CI, where the jobs run, and that the lint does not depend on
  Galaxy being up.

### Modified Capabilities

## Impact

- Branch: `ci/lint-without-galaxy`
- Files: `.github/workflows/ansible-lint.yml`, `.github/workflows/openspec-archive.yml` (new),
  `.github/scripts/install-collections.sh` (new), `.github/actionlint.yaml` (new), `requirements.yml`,
  `requirements.txt` (new), `ansible.cfg` (new), `.gitignore` (new), `.ansible-lint`, `README.md`,
  `openspec/`.
- No change to the role's tasks, defaults or behaviour. PR title type `ci`: no release.
- Needs the `yakir-ansible-role-gitconfig` scale set (already live) and, for the archive workflow,
  the `OPENSPEC_ARCHIVE_TOKEN` secret.
