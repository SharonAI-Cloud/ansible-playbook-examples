# AGENTS.md — guidance for AI coding agents working in this repository

This repository is a **public, customer-facing collection of annotated Ansible
examples**. Every file is documentation: comments should explain *why* a task
or setting exists and what can go wrong, not merely restate the YAML.
User-facing setup and usage instructions live in `README.md` — do not duplicate
them here.

## Purpose & scope

Minimal, self-contained roles for configuring Linux hosts, focused on
**AlmaLinux 10** (`cpu` group) and **Ubuntu 24.04 `noble`** (`gpu` group).
Customers copy this repository as a starting point. Favor clarity, safety, and
correctness over feature sprawl.

## Layout

```text
playbooks/site.yml        # Entry point; roles run users -> ssh -> system_packages
roles/<name>/             # Self-contained roles: defaults/, tasks/, meta/, molecule/, ...
inventories/example/      # Example inventory (hosts.yml + group_vars/{all,cpu,gpu}.yml)
.github/workflows/ci.yml  # Static validation + per-role Molecule matrix on changed roles
```

## Conventions

- **Modules**: Always use FQCNs (`ansible.builtin.*`, `ansible.posix.*`).
  Declare required Galaxy collections in `requirements.yml`.
- **Variables**: Give every role variable a documented default in
  `roles/<name>/defaults/main.yml` and prefix all role-internal/registered
  variables (including in `roles/<name>/molecule/`) with `<role>_` to satisfy
  `ansible-lint` `var-naming[no-role-prefix]`.
- **Merge idiom**: Use a base list `<role>_list` plus an additive
  `<role>_extra_list` merged and deduplicated so subgroups (`cpu`, `gpu`) can
  extend defaults without duplicating them (see `roles/users`,
  `roles/system_packages`).
- **Distro support**: Branch on `ansible_facts['os_family']` (`Debian` vs
  `RedHat`; avoid the deprecated bare `ansible_os_family` fact). Prefer
  `ansible.builtin.package` unless manager-specific options are needed.
  - SSH service: `ssh` (Ubuntu) vs `sshd` (AlmaLinux/RHEL).
  - Admin group: `sudo` (Ubuntu) vs `wheel` (AlmaLinux/RHEL).
  - AlmaLinux minimal images preinstall `curl-minimal`/`wget-minimal`, which
    conflict with full `curl`/`wget` unless installed via `ansible.builtin.dnf`
    with `allowerasing: true`.
- **Safety**: Validate config before deploying (`visudo -cf`, `sshd -t`); use
  `no_log` on tasks handling passwords or secrets; keep `--check --diff` runs
  side-effect free (for example, guard `apt: update_cache: true` with
  `not ansible_check_mode`).
- **Tags**: Give every role in `playbooks/site.yml` a tag matching its purpose
  (`users`, `ssh`, `packages`). Keep `users` before `ssh` so SSH keys are in
  place before password authentication is disabled.
- **Secrets & data**: Never commit real hostnames, IPs, SSH keys, or password
  hashes. Use RFC 5737 documentation IPs (`192.0.2.0/24`), empty
  `authorized_keys: []` in example inventories, and clearly labeled throwaway
  test values.

## Validation (run before committing)

```bash
prek run --all-files
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --syntax-check
ansible-inventory -i inventories/example/hosts.yml --list > /dev/null
```

For role changes, run that role's Molecule Docker suite (requires Docker):

```bash
(cd roles/<name> && molecule test)
```

Keep Molecule containers non-privileged:
- Roles that do not manage `systemd` services (`users`, `system_packages`) use
  plain `sleep infinity` containers with zero extra capabilities.
- Roles that reload `systemd` services (`ssh`) use `privileged: false`,
  `cgroupns_mode: private`, `CAP_SYS_ADMIN`, and `seccomp=unconfined` /
  `apparmor=unconfined` only so PID 1 can remount the container's own
  `/sys/fs/cgroup` read-write (without exposing host devices or
  `/proc/sys/fs/binfmt_misc`).

## Checklist for adding a new role

1. `roles/<name>/{defaults,tasks,meta}/main.yml` (plus `templates/`, `handlers/`
   as needed).
2. Documented defaults, including `<name>_extra_list` where subgroup overrides
   make sense.
3. `meta/main.yml` with `namespace: sharonai`, `license: MIT`, and supported
   platforms (`Ubuntu: [noble]`, `EL: ["10"]`).
4. Per-role Molecule scenario under `roles/<name>/molecule/default/` testing
   AlmaLinux 10 and Ubuntu 24.04 (including idempotence and `verify.yml`). CI
   automatically detects and runs any changed role containing `molecule/`.
5. Role entry and tag in `playbooks/site.yml`.
6. Annotated example variables in `inventories/example/group_vars/`.
7. Update `README.md` (included roles, layout tree, tags, Molecule section).
