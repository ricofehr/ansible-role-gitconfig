# ansible-role-gitconfig

A simple role who executes some git config command, view defaults/main.yml

## Lint

```sh
pip install -r requirements.txt
.github/scripts/install-collections.sh   # requirements.yml into collections/ (Galaxy, else GitHub)
ansible-lint --offline                   # profile "production" (.ansible-lint)
```

CI (`.github/workflows/ansible-lint.yml`, check `Ansible Lint`) runs the same commands on the
self-hosted `yakir` runners, and first checks that `community.general.git_config` resolves from
`collections/`. The install script falls back to each collection's GitHub repository at
a pinned commit when Galaxy fails. Bumping a collection in `requirements.yml` means bumping its line
in the script's `FALLBACK` table too; every run checks it.
