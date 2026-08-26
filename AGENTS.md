# ansible-role-nodejs

Ansible role that installs Node.js and npm on RHEL/CentOS or Debian/Ubuntu hosts via NodeSource.

## Architecture in a paragraph

A playbook that needs Node.js on a target host declares `nodejs_version` and includes this role,
rather than hand-rolling NodeSource repo setup per distro. `tasks/main.yml` is the entry point: it
branches on `ansible_os_family` to run `setup-Debian.yml` or `setup-RedHat.yml`, each of which
adds the matching NodeSource repository and installs the `nodejs` package for that distro family
(RHEL 8+ also disables the built-in AppStream `nodejs` module first, since it conflicts with
NodeSource's package). Both branches converge back into shared logic in `main.yml` that creates
the global npm install directory, templates `/etc/profile.d/npm.sh` to put it on `$PATH`, and
installs any packages listed in `nodejs_npm_global_packages` or pointed to by
`nodejs_package_json_path`. The role declares no dependencies (`meta/main.yml`), and nothing in
this repo depends on it — like any Galaxy role, it's consumed by listing it under a playbook's
`roles:`.

## File map

```
.ansible-lint              # ansible-lint config: suppresses rule IDs 405 and 204
.github/
  FUNDING.yml               # GitHub Sponsors/Patreon links (upstream role author's)
  stale.yml                 # probot-stale bot config for issues/PRs
.travis.yml                 # CI: runs `molecule test` across a distro matrix
.yamllint                   # yamllint config: raises max line length to 220 (warning only)
defaults/
  main.yml                   # role's default variables (nodejs_version, npm_config_prefix, etc.)
meta/
  main.yml                   # Galaxy metadata: supported platforms, tags, no role dependencies
molecule/
  default/
    converge.yml              # test playbook: applies geerlingguy.nodejs (this role) with sample npm packages
    molecule.yml               # scenario config: Docker driver, lint step, platform image
    playbook-latest.yml        # converge variant pinned to nodejs_version 13.x
tasks/
  main.yml                    # entry point: OS dispatch, then npm dir/PATH/global-package setup
  setup-Debian.yml             # NodeSource apt repo + nodejs package (Debian/Ubuntu)
  setup-RedHat.yml              # NodeSource yum repo + nodejs package (RHEL/CentOS)
templates/
  npm.sh.j2                   # /etc/profile.d/npm.sh: exports PATH/NPM_CONFIG_PREFIX/NODE_PATH
```

## Commands

Test dependencies (matches `.travis.yml`):

```bash
pip install molecule yamllint ansible-lint docker
```

Lint (also runs as the `lint:` step inside `molecule test`):

```bash
yamllint .
ansible-lint
```

Full scenario test, requires Docker:

```bash
molecule test
```

Test against a specific distro image (matches the `.travis.yml` matrix — `centos8`, `centos7`,
`ubuntu1804`, `ubuntu1604`, `debian9`):

```bash
MOLECULE_DISTRO=centos7 molecule test
```

Test against the `playbook-latest.yml` converge variant (nodejs_version 13.x) instead of the
default converge playbook:

```bash
MOLECULE_PLAYBOOK=playbook-latest.yml molecule test
```

`molecule/default/converge.yml` references the role under test as `geerlingguy.nodejs`, but
there's no `molecule/default/requirements.yml` installing anything by that name, and
`meta/main.yml` declares no `role_name` override either. A bare `molecule test` from a plain
`ansible-role-nodejs` checkout can't resolve the role — it only works in CI because
`.travis.yml` renames the checked-out directory to `geerlingguy.$ROLE_NAME` first
(`mv ansible-role-$ROLE_NAME geerlingguy.$ROLE_NAME`). Do the same rename locally before
running `molecule test` from a fresh checkout.

## Conventions

- Keep the OS-specific setup split (`setup-Debian.yml` / `setup-RedHat.yml`): each file owns its
  distro's repo/key format and stops once the `nodejs` package is installed. Shared behavior
  (npm directory, `$PATH`, global packages) stays in `tasks/main.yml` after the OS branch.
- `nodejs_version` strings follow NodeSource's own version-line naming (`"12.x"`, `"14.x"`, etc.);
  don't hardcode a specific patch version.
- New global-package or `package.json`-install behavior belongs in `tasks/main.yml`, not inside
  either OS-specific file, so it isn't duplicated per distro.

## See also

- [README.md](README.md) — usage, role variables, example playbook
- [CONTRIBUTING.md](CONTRIBUTING.md) — how to open a PR against this role
