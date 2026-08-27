# ansible-role-nodejs

Ansible role that installs Node.js and npm on RHEL/CentOS or Debian/Ubuntu hosts via NodeSource.

This is a fork of [geerlingguy/ansible-role-nodejs](https://github.com/geerlingguy/ansible-role-nodejs).
See [AGENTS.md](AGENTS.md) for how the role is structured internally and the full command
reference (lint, molecule test scenarios).

## Requirements

None.

## Role variables

Defaults live in `defaults/main.yml`:

    nodejs_version: "12.x"

The Node.js version line to install. Other NodeSource lines (`"8.x"`, `"14.x"`, etc.) work on any
currently-supported Debian/Ubuntu or RHEL/CentOS release.

    # nodejs_install_npm_user: username

The user global npm packages install as. Not set by default — when left undefined,
`tasks/main.yml` computes it via a fact as `"{{ ansible_user | default(lookup('env', 'USER')) }}"`
(the connecting Ansible user, falling back to the local `$USER` env var).

    npm_config_prefix: "/usr/local/lib/npm"

The global installation directory. Must be writeable by `nodejs_install_npm_user`.

    npm_config_unsafe_perm: "false"

Set `true` to suppress npm's UID/GID switching when running package scripts. Installing as a
non-root user fails unless this is `true`.

    nodejs_npm_global_packages: []

A list of npm packages to install globally, each with a `name` and optional `version`:

    nodejs_npm_global_packages:
      # Install a specific version of a package.
      - name: jslint
        version: 0.9.3
      # Install the latest stable release of a package.
      - name: node-sass
      # This shorthand syntax also works (same as previous example).
      - node-sass

    nodejs_package_json_path: ""

Path to a `package.json` to install globally via Ansible's `npm` module (e.g.
`"/var/www/app/package.json"`).

## Dependencies

None.

## Example playbook

    - hosts: utility
      vars_files:
        - vars/main.yml
      roles:
        - nodejs

*Inside `vars/main.yml`*:

    nodejs_npm_global_packages:
      - name: jslint
      - name: node-sass

The role name under `roles:` depends on how you pull this repo in (Galaxy name, or a path/name
set in your `requirements.yml`) — substitute whatever name you gave it there.

## Testing locally

This role is tested with [Molecule](https://molecule.readthedocs.io/) against Docker containers.
See [AGENTS.md](AGENTS.md#commands) for the full command set (lint, single-distro runs, the
latest-Node.js scenario).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT

## Author information

Originally created in 2014 by [Jeff Geerling](https://www.jeffgeerling.com/), author of
[Ansible for DevOps](https://www.ansiblefordevops.com/).
