# ansible-playbook-examples

Minimal, annotated example Ansible playbook and self-contained roles for configuring Linux hosts (AlmaLinux 10 for CPU nodes and Ubuntu 24.04 `noble` for GPU nodes). Use this repository as a starting point and add your own inventories, groups, and roles to automate the rest of your fleet.

Included roles:

- **`roles/users`** — create/update/remove users, manage `authorized_keys`, merge per-group additive users/keys via `users_extra_list`, and configure `visudo`-validated passwordless `/etc/sudoers.d/` drop-ins.
- **`roles/ssh`** — deploy `/etc/ssh/sshd_config.d/00-hardening.conf` (takes precedence over distro drop-ins such as `50-cloud-init.conf` and `50-redhat.conf`), validate with `sshd -t`, and assert effective settings with `sshd -T`.
- **`roles/system_packages`** — install shared baseline packages (`system_packages_list`) and additive subgroup packages (`system_packages_extra_list`) across `dnf` (AlmaLinux) and `apt` (Ubuntu).

> Working with an AI coding agent on this repo? See [AGENTS.md](AGENTS.md) for conventions and the validation workflow.

## Repository Layout

```text
.
├── .github/
│   └── workflows/
│       └── ci.yml             # CI workflow (yamllint, ansible-lint, syntax & inventory checks)
├── AGENTS.md                  # Conventions & validation workflow for AI coding agents
├── LICENSE                    # MIT
├── ansible.cfg                # Loads roles from ./roles; no default inventory (forces -i)
├── mise.toml                  # Optional Python + .venv + Galaxy + Molecule tasks
├── prek.toml                  # Linting hooks (builtin + yamllint + ansible-lint)
├── requirements.yml           # Required Galaxy collection (ansible.posix)
├── inventories/
│   └── example/
│       ├── hosts.yml          # Example hosts (cpu = AlmaLinux 10, gpu = Ubuntu 24.04)
│       └── group_vars/
│           ├── all.yml        # Shared users and SSH hardening settings
│           ├── cpu.yml        # CPU-node (AlmaLinux 10) extra users/overrides
│           └── gpu.yml        # GPU-node (Ubuntu 24.04) extra users/overrides
├── playbooks/
│   └── site.yml               # Entry-point playbook (users, ssh, system_packages)
└── roles/
    ├── users/                 # Self-contained user & authorized_keys role (with molecule/)
    ├── ssh/                   # Self-contained OpenSSH hardening role (with molecule/)
    └── system_packages/       # Self-contained baseline package installation role (with molecule/)
```

## Prerequisites

Target hosts need Python 3 and an OpenSSH server reachable over SSH with a user that has `sudo` privileges (`almalinux` on `cpu` nodes and `ubuntu` on `gpu` nodes in `inventories/example/hosts.yml`).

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
2. Edit `inventories/example/group_vars/all.yml`, `cpu.yml`, and `gpu.yml`:
   - Add your real SSH public key(s) to `authorized_keys` (they are intentionally left empty as `[]` in this example).
   - Replace the example `password` hash (currently a salted SHA-512 hash of `example`, generated with `openssl passwd -6 example`).

> **Warning**: By default, `users_authorized_keys_exclusive` is `true` (an empty `authorized_keys: []` removes any existing `~/.ssh/authorized_keys` file) and `ssh_password_authentication` is `"no"`. Add your active SSH public key and run with `--check --diff` before applying.
>
> **Notes**:
> - **Supported OSes**: This repo intentionally targets **Ubuntu 24.04 (`noble`)** and **AlmaLinux 10** so `meta/main.yml` matches what is actively tested in Molecule.
> - **Pre-existing groups**: Any Unix group listed in `users_list[].groups` must already exist on the host (`sudo` on Ubuntu, `wheel` on AlmaLinux/RHEL). Create custom groups first with `ansible.builtin.group`.
> - **Check mode**: `ansible.posix.authorized_key` checks diffs for existing users, but is skipped for brand-new users that do not exist yet during a `--check` dry-run. `apt` cache refresh is also skipped in check mode so dry-runs stay side-effect free.
> - **Host key checking**: `ansible.cfg` sets `host_key_checking = False` for convenient first-time bootstrap; re-enable it (remove the line or set `True`) for production fleets.
> - **AlmaLinux `curl-minimal` / `wget-minimal`**: Minimal AlmaLinux images preinstall `curl-minimal` (and sometimes `wget-minimal`), which conflict with the full `curl`/`wget` packages. See the commented `ansible.builtin.dnf` + `allowerasing: true` example in `roles/system_packages/tasks/main.yml`.

## Usage

Dry-run on a single host, group, or the whole inventory first:

```bash
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --limit cpu-001 --check --diff
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --limit gpu --check --diff
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --check --diff
```

Apply to a single host, group, or all hosts:

```bash
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --limit cpu-001
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml
```

Run a single role by tag (`users`, `ssh`, or `packages`):

```bash
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --tags users
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --tags ssh
ansible-playbook -i inventories/example/hosts.yml playbooks/site.yml --tags packages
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
- **Customize defaults**: Check `roles/users/defaults/main.yml` and `roles/ssh/defaults/main.yml` for all available variables (including `users_extra_list`, `ssh_extra_config`, and `ssh_match_blocks`).

## Testing with Molecule

Requires Docker. Each role carries its own Molecule scenario under `roles/<name>/molecule/default/` testing AlmaLinux 10 and Ubuntu 24.04 (including an idempotence pass and `verify.yml` assertions):

- **`roles/users`** and **`roles/system_packages`** run in plain, unprivileged containers (`sleep infinity`, no `systemd`, no extra capabilities).
- **`roles/ssh`** runs in non-privileged `systemd` containers with private cgroup v2 namespaces and `CAP_SYS_ADMIN` (only so `systemd` can remount the container's own `/sys/fs/cgroup` read-write to test the `Reload sshd` handler).

```bash
pip install --upgrade molecule "molecule-plugins[docker]"
ansible-galaxy collection install community.docker
# Or with mise: mise run setup-test

# Test an individual role:
(cd roles/users && molecule test)
(cd roles/ssh && molecule test)
(cd roles/system_packages && molecule test)

# Or test all roles:
mise run test
```

## Linting & CI

Local pre-commit checks:

```bash
prek install
prek run --all-files
```

GitHub Actions (`.github/workflows/ci.yml`) runs `yamllint`, `ansible-lint`, `ansible-playbook --syntax-check`, and `ansible-inventory` validation automatically on pull requests and pushes to `main`. The `molecule` job runs per role in a parallel matrix **only** when files inside `roles/<name>/` change.

## License

MIT — see [LICENSE](LICENSE).
