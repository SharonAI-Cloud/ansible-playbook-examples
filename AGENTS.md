# AGENTS.md — guidance for AI coding agents working in this repository

This repository is a **public, customer-facing collection of annotated Ansible
examples**. Every file is documentation: comments must teach, not just label.
User-facing setup and usage instructions live in `README.md` — do not duplicate
them here.

## Purpose & scope

Minimal, self-contained roles for configuring Linux hosts (Ubuntu 22.04/24.04,
AlmaLinux 9). Customers copy this repo as a starting point. Favor clarity and
correctness over cleverness or feature coverage.

## Layout

```text
playbooks/site.yml        # Entry point; roles run packages -> users -> ssh
roles/<name>/             # Self-contained roles: defaults/, tasks/, meta/, templates/, handlers/
inventories/example/      # Example inventory (hosts.yml + group_vars/all.yml)
```

## Conventions

- **Modules**: always use FQCNs (`ansible.builtin.*`, `ansible.posix.*`).
  Required collections are declared in `requirements.yml`.
- **Variables**: every role variable gets a documented default in
  `roles/<name>/defaults/main.yml` with a comment explaining what it does.
- **Merge idiom**: base list `<role>_list` + additive `<role>_extra_list`,
  merged by name and deduplicated, so subgroups can extend without duplicating
  the base list (see `roles/users`, `roles/packages`).
- **Distro support**: branch on `ansible_facts.os_family` (`Debian` vs `RedHat`; the bare `ansible_os_family` shortcut is deprecated in newer ansible-core);
  prefer the generic `ansible.builtin.package` module unless manager-specific
  options are needed. Service names differ: `ssh` (Ubuntu) vs `sshd` (RHEL-family);
  the administrative group differs: `sudo` (Ubuntu) vs `wheel` (RHEL-family).
- **Safety**: validate config before deploying (`visudo -cf`, `sshd -t`);
  use `no_log` on any task handling passwords or keys; keep check-mode
  (`--check --diff`) runs side-effect free.
- **Tags**: every role gets a tag in `playbooks/site.yml` matching its name,
  so `--tags <role>` works. Keep `users` before `ssh`.
- **Secrets & data**: never commit real hostnames, IPs, keys, or password
  hashes. Use documentation IPs (`192.0.2.0/24`, RFC 5737) and obviously
  fake example values.
- **Comments**: tutorial-grade — explain *why* a task exists and what can go
  wrong, in the style of the existing roles.

## Validation (run all before committing)

```bash
yamllint -c .yamllint .
ansible-lint --offline
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --syntax-check
ansible-inventory -i inventories/example/hosts.yml --list > /dev/null
```

End-to-end validation (recommended for role changes) — run the playbook against
throwaway containers and verify idempotency (second run must report
`changed=0`):

```bash
docker run -d --name test-ubuntu -p 2222:22 ubuntu:24.04 sleep infinity
docker run -d --name test-almalinux -p 2223:22 almalinux:9 sleep infinity
# Install openssh-server, sudo, python3, create a sudo-capable user, start sshd,
# then run site.yml with a test inventory and --limit, twice.
```

CI (`.github/workflows/ci.yml`) runs the four checks above on every push/PR;
keep them passing.

## Checklist for a new role

1. `roles/<name>/{defaults,tasks,meta}/main.yml` (+ `templates/`, `handlers/` if needed)
2. Documented, commented defaults including any `*_extra_list` merge list
3. `meta/main.yml` with `galaxy_info` (namespace `sharonai`, license MIT,
   supported platforms)
4. Tag added in `playbooks/site.yml`
5. Example variables in `inventories/example/group_vars/all.yml` (commented or
   minimal real values)
6. README section under "Included roles" and usage notes
7. All validation commands above pass; e2e run on Ubuntu **and** AlmaLinux
   containers when the role touches system state
