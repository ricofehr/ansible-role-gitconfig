## Context

The role sits at the repository root (`tasks/`, `defaults/`, `meta/`) and uses one collection,
`community.general` (module `git_config`). The old action installed `requirements.yml` from Galaxy,
which is down. The cluster runners use GitHub's stock runner image: git, curl and sudo, no python3.

## Goals / Non-Goals

**Goals:** a green check means ansible-lint ran and passed at profile `production`; a Galaxy outage
does not turn it red; the collection version is reproducible; every job runs on `yakir`.

**Non-Goals:** changing the role; vendoring the collection; caching between runs; a shellcheck job.

## Decisions

- **Run the tools directly instead of the action.** `pip install -r requirements.txt` gives the same
  ansible-core/ansible-lint pair as a local venv; `ansible-lint --offline` stops ansible-lint from
  installing `requirements.yml` itself.
- **`collections/` at the root, found through `ansible.cfg`.** ansible-lint and ansible-galaxy read
  `ansible.cfg` from the working directory, so CI and local runs need no environment variable. The
  directory is gitignored and excluded in `.ansible-lint`.
- **Fallback by commit SHA, not by tag.** Tags can move; `git+https://…,<sha>` cannot. The table
  (`name version commit`) lives in the install script and is checked against `requirements.yml` on
  every run, so a pin bumped without its commit fails even while Galaxy is up.
- **Installed version read from `MANIFEST.json`** in `collections/`, not from
  `ansible-galaxy collection list`, which also searches other paths.
- **Pins parsed once** into a variable, so a broken `requirements.yml` fails under `set -e`.
- **The install serves reproducibility, and a step proves it is used.** The role has no playbook, so
  ansible-lint's `production` rules reach a verdict even when `git_config` does not resolve; `--offline`
  alone keeps a Galaxy outage from turning the check red. The job therefore runs
  `ansible-doc --json -t module community.general.git_config` through the same `ansible.cfg` before
  the lint and checks the module's file is under `collections/` (ansible-doc exits 0 on an unknown
  module), so a collection that does not resolve fails the check instead of passing unnoticed.
- **Pin 12.2.0**, the version the owner's other repositories pin; lint passes with it.

## Risks / Trade-offs

- [GitHub down as well] → the job fails red, which is right: nothing was linted.
- [Dependabot bumps `requirements.yml` alone] → the table check fails and names both versions.
- [pip resolves unpinned transitive dependencies] → same as the action; the direct tools are pinned.

## Follow-ups

- **Tag commits checked on every run.** The version column alone does not prove the commit; `git ls-remote --tags` of `refs/tags/<version>` (and its peeled `^{}` line) must equal the fallback commit, so a mistyped commit fails on every run instead of at the next Galaxy outage. It costs one request per collection to GitHub, which the fallback needs anyway.
- **Dependabot.** Weekly updates for GitHub Actions, the pip-pinned lint tools and every other supported manifest; Galaxy collections have no Dependabot ecosystem, so they stay manual (with their fallback line).
- **Unreachable GitHub is reported as such.** The tag lookup retries twice (5 s, 10 s); when GitHub still cannot be reached, the error says so instead of reporting the tag as missing.
