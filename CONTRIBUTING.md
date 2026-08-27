# Contributing

Ansible role that installs Node.js and npm on RHEL/CentOS or Debian/Ubuntu hosts via NodeSource.

## Development setup

See [AGENTS.md](AGENTS.md#commands) for lint and Molecule test commands — not repeated here.

## Opening a PR

Use this repo's PR template — link the ticket or issue and describe how the change was verified
(which Molecule scenario/distro you ran).

## Before you open a PR

- [ ] `yamllint .` and `ansible-lint` pass locally
- [ ] `molecule test` passes for at least one affected distro
- [ ] Docs (`README.md`/`AGENTS.md`) updated if this changes role variables, supported platforms,
      or how the role is used
