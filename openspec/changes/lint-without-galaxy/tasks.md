## 1. Pinned tools and collections

- [x] 1.1 Add `requirements.txt` (ansible-core 2.22.1, ansible-lint 26.11.1) and pin `community.general` 12.2.0 in `requirements.yml`
- [x] 1.2 Add `ansible.cfg` (`collections_path = ./collections`), gitignore `collections/`, exclude it in `.ansible-lint`
- [x] 1.3 Add `.github/scripts/install-collections.sh`: fallback table checked against `requirements.yml`, Galaxy install with a timeout, GitHub fallback at the pinned commit, installed version read from `MANIFEST.json`
- [x] 1.4 Check locally: with Galaxy down the fallback installs 12.2.0; a changed pin fails naming both versions; a broken `requirements.yml` fails; shellcheck clean; `ansible-lint --offline` passes at profile `production`

## 2. Workflows on yakir

- [x] 2.1 Rewrite `.github/workflows/ansible-lint.yml` (job `build`, name `Ansible Lint`): `runs-on: yakir`, timeout, `contents: read`, checkout and setup-python pinned by SHA, the install script, an `ansible-doc` check that `community.general.git_config` resolves from `collections/`, `ansible-lint --offline`
- [x] 2.2 Add `.github/actionlint.yaml` declaring `yakir`; actionlint clean

## 3. OpenSpec and docs

- [x] 3.1 `openspec init`, copy the shared `openspec-archive.yml` verbatim
- [x] 3.2 README: how to lint locally and what CI runs

## 4. Live check

- [x] 4.1 On the PR: `Ansible Lint` runs on a `yakir-ansible-role-gitconfig` runner pod and passes while Galaxy is down (the log shows the fallback path) Done: on PR #1, both runs passed on `yakir-ansible-role-gitconfig` runner pods (e.g. `yakir-ansible-role-gitconfig-runner-mxfbj`); the log shows the GitHub fallback and profile `production` passing.

## 5. Follow-ups asked during review

- [x] 5.1 Check on every run that each fallback commit is the commit its release tag points to (`git ls-remote`, annotated tags peeled); a mistyped commit fails at once. Verified locally: the real table passes, a commit with one changed character fails naming both commits
- [x] 5.2 Add `.github/dependabot.yml` (weekly, minor/patch grouped per ecosystem) for every manifest Dependabot supports; list the uncovered pins in its header. Validated with `check-jsonschema --builtin-schema vendor.dependabot`
- [x] 5.3 Retry the tag lookup twice and report an unreachable GitHub separately from a wrong tag. Verified: with github.com redirected to an invalid host, every collection fails with "could not reach GitHub"; the real table passes
