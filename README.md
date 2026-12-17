# ansible-playbook-examples

Minimal, annotated example Ansible playbook and self-contained roles for configuring Linux hosts (Ubuntu 22.04 `jammy` / 24.04 `noble`, AlmaLinux 9). Use this repository as a starting point and add your own inventories, groups, and roles to automate the rest of your fleet.

Included roles:

- **`roles/packages`** — install/remove system packages via `apt`/`dnf` (dispatched automatically per distro family) with a base+extra merge-friendly list API.
- **`roles/users`** — create/update/remove users, manage `authorized_keys`, merge per-group additive users/keys via `users_extra_list`, and configure `visudo`-validated passwordless `/etc/sudoers.d/` drop-ins.
- **`roles/ssh`** — deploy `/etc/ssh/sshd_config.d/00-hardening.conf` (takes precedence over `50-cloud-init.conf`), validate with `sshd -t`, and assert effective settings with `sshd -T`.

> Working with an AI coding agent on this repo? See [AGENTS.md](AGENTS.md) for the conventions and validation workflow.

## Repository Layout

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml             # CI workflow (yamllint, ansible-lint, syntax & inventory checks)
├── AGENTS.md                # Conventions & validation workflow for AI coding agents
├── LICENSE                  # MIT
├── ansible.cfg              # Loads roles from ./roles; no default inventory (forces -i)
├── mise.toml                  # Optional Python + .venv + Galaxy setup tasks
├── prek.toml                  # Linting hooks (builtin + yamllint + ansible-lint)
├── requirements.yml           # Required Galaxy collection (ansible.posix)
├── inventories/
│   └── example/
│       ├── hosts.yml          # Example hosts (using documentation IPs)
│       └── group_vars/
│           └── all.yml        # Shared users, SSH keys, and SSH hardening settings
├── playbooks/
│   └── site.yml               # Entry-point playbook (runs packages, users, then ssh)
└── roles/
    ├── packages/              # Self-contained apt/dnf package role
    ├── users/                 # Self-contained user & authorized_keys role
    └── ssh/                   # Self-contained OpenSSH hardening role
```

## Prerequisites

Target hosts need Python 3 and an OpenSSH server reachable over SSH with a user that has `sudo` privileges (defaults to `ubuntu` in `inventories/example/hosts.yml`).

**RHEL-family hosts (AlmaLinux, Rocky, RHEL):** set `ssh_service_name: sshd` for those hosts or their group (e.g. in `group_vars/rhel/`) — the SSH service is named `sshd` there, not `ssh`. See the commented `rhel` group example in `inventories/example/hosts.yml`.

> **RHEL-family package gotcha**: AlmaLinux/RHEL preinstall `curl-minimal`/`wget-minimal`, which conflict with the full `curl`/`wget` packages. Installing those fails with a dnf Depsolve error unless the minimal package is erased — see the commented `ansible.builtin.dnf` + `allowerasing` example in `roles/packages/tasks/main.yml`.

### Option A: Using `mise`

```bash
mise trust
mise install
mise run setup
```

### Option B: Standard Python virtualenv

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade ansible-core
ansible-galaxy collection install -r requirements.yml --force
```

## Before You Run

1. Update `inventories/example/hosts.yml` with your host IPs/hostnames and `ansible_user`.
2. Edit `inventories/example/group_vars/all.yml`:
   - Add your real SSH public key(s) to `authorized_keys` (they are intentionally left empty as `[]` in this example).
   - Replace the example `password` hash (currently a salted SHA-512 hash of `example`, generated with `openssl passwd -6 example`).
   - Adjust `packages_list` to the packages you want managed (the example installs `ca-certificates` and `git`).

> **Warning**: By default, `users_authorized_keys_exclusive` is `true` (an empty `authorized_keys: []` removes any existing `~/.ssh/authorized_keys` file) and `ssh_password_authentication` is `"no"`. Add your active SSH public key and run with `--check --diff` before applying.
>
> **Notes**:
> - Any Unix group referenced in a user's `groups` must already exist on the target host; `ansible.builtin.user` fails with `Group <name> does not exist` otherwise. Create groups first (e.g. with `ansible.builtin.group`) or use groups that ship with the distro — note the administrative group is `sudo` on Ubuntu/Debian but `wheel` on RHEL-family hosts.
> - In `--check` mode, `authorized_keys` management tasks are skipped (the `ansible.posix.authorized_key` module does not support check mode), so `--check --diff` will not show changes to SSH keys.
> - `ansible.cfg` sets `host_key_checking = False` for convenient first-time bootstrap of new hosts. Re-enable it (remove the line from `ansible.cfg`) for production fleets where host-key pinning matters.

## Usage

Dry-run on a single host or the whole inventory first:

```bash
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --limit node-001 --check --diff
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --check --diff
```

Apply to a single host or all hosts:

```bash
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --limit node-001
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml
```

Run a single role by tag (`packages`, `users`, or `ssh`):

```bash
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --tags packages
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --tags users
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --tags ssh
```

## Post-Run Verification

Keep your current SSH session open while testing a new connection in a second terminal, then verify on the target host:

```bash
id alice
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|maxauthtries|loglevel) '
```

## Extending This Repo

- **Add environments**: Copy `inventories/example/` (e.g. `inventories/staging/`, `inventories/production/`).
- **Add host groups**: Define new groups under `all.children` in `hosts.yml` and place group-specific variables in `group_vars/<group>.yml`.
- **Add roles**: Create new roles under `roles/<name>/` and list them in `playbooks/site.yml`.
- **Customize defaults**: Check `roles/packages/defaults/main.yml`, `roles/users/defaults/main.yml` and `roles/ssh/defaults/main.yml` for all available variables (including `packages_extra_list`, `users_extra_list`, `ssh_extra_config`, and `ssh_match_blocks`).
- **Conventions for new code**: See [AGENTS.md](AGENTS.md) for the repo's conventions and the validation workflow (also written for AI coding agents).

## Linting & CI

Local pre-commit checks:

```bash
prek install
prek run --all-files
```

GitHub Actions (`.github/workflows/ci.yml`) runs `yamllint`, `ansible-lint`, `ansible-playbook --syntax-check`, and `ansible-inventory` validation automatically on pull requests and pushes to `main`.

## License

MIT — see [LICENSE](LICENSE).
