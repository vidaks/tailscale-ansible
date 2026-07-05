# tailscale-ansible

An Ansible project that installs and configures [Tailscale](https://tailscale.com/)
on Fedora hosts with a strict security posture: no DNS takeover, no default-route
changes, no peer-advertised routes, no exit-node advertisement, and a single
custom UDP port opened in the discovered firewalld zone.

The project ships with a single role (`tailscale`) and is structured to grow —
adding further roles to the same repository follows the conventions described
below.

## Features

- **Upstream packaging.** Installs from Tailscale's official Fedora repository,
  not distribution packages — version matches Tailscale's published stable track.
- **No DNS side-effects.** `--accept-dns=false`; `/etc/resolv.conf` checksum is
  snapshotted pre-apply and asserted unchanged post-apply.
- **No routing side-effects.** `--accept-routes=false`; the host default route
  is snapshotted pre-apply and asserted unchanged post-apply. Any drift fails
  the play with a before/after diff.
- **No exit-node role.** `--advertise-exit-node=false` and no subnet advertising.
- **Deny-by-default inbound.** `--shields-up`; tailnet peers cannot reach the
  host until explicitly allowed.
- **Rootless CLI.** `--operator=<user>` lets a local user run `tailscale` without
  sudo for status/diagnostics.
- **Custom listen port.** Default is Tailscale's documented `41641`; override to
  any valid UDP port (a non-obvious high port in the IANA dynamic range,
  `49152..65535`, is recommended).
- **Scoped firewall changes.** Exactly one port is opened, in the firewalld
  zone that actually holds the default-route interface — discovered at runtime,
  never assumed.
- **Vaulted credentials.** Auth key is read from an `ansible-vault` encrypted
  file; the plaintext never enters the repository or the process arguments
  of any task that logs.
- **Idempotent.** A clean second apply reports zero changes. `tailscale up`
  runs only when the backend is not already in the `Running` state; otherwise
  `tailscale set` reconciles any configuration drift.
- **Standalone verification.** A read-only `verify.yml` playbook asserts the
  posture at any time without modifying state.

## Requirements

### Control node (where `ansible-playbook` runs)

- `ansible-core` 2.15 or newer
- Collections: `ansible.posix`, `community.general` (installed via
  `requirements.yml`)

### Managed node

- Fedora (tested on Fedora 43)
- `systemd`
- `firewalld` as the active firewall manager
- Python 3 available to Ansible
- A user account with `sudo` privileges (the playbook escalates per-task;
  no play-level `become`)

## Quick start

Clone the repository, then perform the steps below on the control node.

### 1. Install dependencies

```bash
ansible-galaxy collection install -r requirements.yml
```

### 2. Create the vault password file

```bash
umask 077
printf '%s' 'your-strong-passphrase' > .vault_pass
chmod 600 .vault_pass
```

Store the passphrase in a password manager. If it is lost, the encrypted vault
contents are unrecoverable.

### 3. Create the inventory

```bash
cat > inventory.ini <<'EOF'
[tailscale_nodes]
node1 ansible_host=<ip-or-hostname> ansible_user=<user>
EOF
```

For a local-only setup, use `ansible_connection=local`.

### 4. (Optional) Override role defaults

Only required if a default does not suit your environment. The typical override
is the UDP listen port:

```bash
mkdir -p group_vars/all
cat > group_vars/all/vars.yml <<'EOF'
---
tailscale_listen_port: 41641   # pick any valid UDP port
EOF
```

See [Role variables](#role-variables) for the full list.

### 5. Generate a Tailscale auth key

Create a pre-authorized, non-reusable, non-ephemeral key in the
[Tailscale admin console](https://login.tailscale.com/admin/settings/keys).
Use the shortest practical expiration (90 days maximum is recommended).

### 6. Encrypt the auth key

```bash
ansible-vault create group_vars/all/vault.yml
```

File contents:

```yaml
tailscale_authkey: tskey-auth-XXXXXXXXXXXXXXXXXXXXXXXXXX
```

### 7. Apply

```bash
ansible-playbook site.yml --check --diff    # dry run
ansible-playbook site.yml                    # apply
ansible-playbook verify.yml                  # read-only verification
ansible-playbook site.yml                    # must report changed=0
```

## Role variables

### Required

Supplied via the encrypted vault (`group_vars/all/vault.yml` by convention).

| Variable            | Purpose                                         |
| ------------------- | ----------------------------------------------- |
| `tailscale_authkey` | Pre-authorized auth key from the admin console. |

### Defaults

Defined in `roles/tailscale/defaults/main.yml`. Override in
`group_vars/all/vars.yml` or per-host `host_vars/<hostname>.yml`.

| Variable                         | Default                              | Description                                                                                          |
| -------------------------------- | ------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| `tailscale_listen_port`          | `41641`                              | UDP port. Privileged ports below 1024 are rejected; IANA dynamic range 49152–65535 is recommended for defense-in-depth. |
| `tailscale_operator_user`        | `{{ ansible_user_id }}`              | Local user permitted to run `tailscale` CLI without sudo.                                            |
| `tailscale_hostname`             | `{{ inventory_hostname_short }}`     | Device name displayed in the admin console.                                                          |
| `tailscale_firewalld_zone`       | `""`                                 | Empty string triggers auto-discovery based on the interface holding the default route.               |
| `tailscale_accept_routes`        | `false`                              | Refuse to install subnet routes advertised by peers.                                                 |
| `tailscale_accept_dns`           | `false`                              | Never modify the host's DNS configuration.                                                           |
| `tailscale_advertise_exit_node`  | `false`                              | Do not advertise this node as an exit node.                                                          |
| `tailscale_advertise_routes`     | `[]`                                 | Subnet CIDRs to advertise. Empty list disables advertising.                                          |
| `tailscale_ssh`                  | `false`                              | Disable Tailscale SSH; OpenSSH remains the only SSH implementation on the host.                      |
| `tailscale_shields_up`           | `true`                               | Block all inbound connections from the tailnet until explicitly allowed.                             |
| `tailscale_repo_name`            | `tailscale-stable`                   | DNF repository name.                                                                                 |
| `tailscale_repo_baseurl`         | `https://pkgs.tailscale.com/stable/fedora/$basearch` | Upstream repository base URL.                                                        |
| `tailscale_repo_gpgkey`          | `https://pkgs.tailscale.com/stable/fedora/repo.gpg`  | GPG key URL used for both `gpgcheck` and `repo_gpgcheck`.                            |

## Usage

Minimal consumer playbook (applied automatically by this project's `site.yml`):

```yaml
- hosts: tailscale_nodes
  gather_facts: true
  become: false
  roles:
    - role: tailscale
```

With overrides at the play level:

```yaml
- hosts: tailscale_nodes
  roles:
    - role: tailscale
      vars:
        tailscale_listen_port: 52187
        tailscale_hostname: edge-1
        tailscale_advertise_routes:
          - 10.20.0.0/24
```

## Verification

`verify.yml` is a read-only playbook that can be run at any time. It asserts:

1. `tailscale status --json` reports `BackendState == Running` and `Self.Online`.
2. The default route is unchanged since the last apply (inline check only; a
   standalone run asserts current validity rather than pre/post drift).
3. `/etc/resolv.conf` checksum is unchanged.
4. The configured UDP port is open in the resolved firewalld zone.
5. `tailscaled` is bound to the configured UDP port.

```bash
ansible-playbook verify.yml
```

## Project layout

```
ansible.cfg                      # inventory path, roles_path, vault_password_file
requirements.yml                 # Galaxy collection dependencies
site.yml                         # apply playbook
verify.yml                       # read-only verification
roles/tailscale/
  defaults/main.yml              # all tunables
  vars/main.yml                  # internal constants
  tasks/
    main.yml                     # orchestration
    preflight.yml                # snapshot state, validate inputs
    install.yml                  # repo, GPG key, package, service
    systemd_override.yml         # pin listen port via drop-in
    resolve_zone.yml             # read-only firewalld zone discovery
    firewall.yml                 # open UDP port in resolved zone
    configure.yml                # tailscale up / tailscale set
    verify.yml                   # post-apply assertions
  handlers/main.yml              # restart tailscaled
  meta/main.yml                  # Galaxy metadata
inventory.ini                    # gitignored — environment-specific
group_vars/all/                  # gitignored — environment-specific
  vars.yml                       # plaintext overrides
  vault.yml                      # ansible-vault encrypted secrets
host_vars/                       # gitignored — optional per-host overrides
.vault_pass                      # gitignored — vault passphrase
```

## Rollback

Disconnect from the tailnet without uninstalling:

```bash
sudo tailscale down
```

Confirm the host's networking is unchanged:

```bash
ip route show default
cat /etc/resolv.conf
```

Optionally remove the machine from the tailnet via the admin console.

Full uninstall:

```bash
IFACE="$(ip -json route show default | python3 -c 'import json,sys;print(json.load(sys.stdin)[0]["dev"])')"
ZONE="$(firewall-cmd --get-zone-of-interface="$IFACE")"
PORT=<configured tailscale_listen_port>

sudo systemctl disable --now tailscaled
sudo dnf remove -y tailscale
sudo firewall-cmd --zone="$ZONE" --remove-port="$PORT/udp" --permanent
sudo firewall-cmd --reload
sudo rm -f /etc/yum.repos.d/tailscale-stable.repo
sudo rm -rf /etc/systemd/system/tailscaled.service.d
```

## Auth key rotation

1. Expire the current key in the admin console.
2. Generate a replacement pre-authorized key with the same tags.
3. `ansible-vault edit group_vars/all/vault.yml` and update `tailscale_authkey`.
4. On the managed node: `sudo tailscale logout` to force re-authentication.
5. `ansible-playbook site.yml` — the role detects the logged-out state and
   runs `tailscale up` with the new key exactly once.

## Vault password rotation

```bash
ansible-vault rekey group_vars/all/vault.yml
# Update .vault_pass with the new passphrase.
```

## Backup and disaster recovery

Tracked content lives on the private remote (`vidaks/tailscale-ansible`, since
2026-07-05; history scrubbed of personal data before first publish — keep real
domains/IPs in `group_vars`, placeholders in tracked files). The gitignored
files are the unrecoverable part: `group_vars/all/{vars,vault}.yml`,
`inventory.ini`, and `CLAUDE.md` exist only on the host and in the plexarr
stack's nightly gitignored-essentials bundle
(`/mnt/data/backups/system/homelab-gitignored_<ts>.tar.gz`, 0600 root, newest
7 kept). `.vault_pass` is in neither — the vault password lives only in the
operator's password manager.

Restore: clone the private remote into `~/source/git/tailscale`, untar the
bundle over it, recreate `.vault_pass` from the password manager. Apply this
repo **after** the headscale repo on a cold rebuild — the client needs
headscale serving to join (`plexarr/docs/disaster-recovery.md` §6 has the full
ordering).

## Client onboarding

Install the Tailscale client on macOS/iOS/Android/Windows/Linux and sign in
to the same tailnet identity used to generate the auth key. The configured
device will appear under *Machines* in the admin console with the hostname
set by `tailscale_hostname`.

To verify a direct (unrelayed) connection from a client:

```bash
tailscale ping <hostname>
```

A response of the form `pong from <host> via <ip>:<port>` indicates a direct
UDP connection. `via DERP(<region>)` indicates the connection is being
relayed, typically because the client-side network blocks outbound UDP to
the configured port or uses symmetric NAT.

## Troubleshooting

| Symptom                                               | Resolution                                                                                                                                       |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `tailscale_authkey is empty` during preflight         | Vault is not being decrypted. Verify `.vault_pass` exists and matches the passphrase used for `group_vars/all/vault.yml`.                        |
| `Resolved firewalld zone is empty` during firewall    | The default-route interface is not assigned to a firewalld zone. Pin the zone explicitly with `tailscale_firewalld_zone: <zone>`.                 |
| `Default route changed after Tailscale apply`         | The route was rewritten despite `--accept-routes=false`. Immediately run `sudo tailscale down` and investigate with `ip rule`, `ip route show table all`. |
| `/etc/resolv.conf changed`                            | Something modified DNS despite `--accept-dns=false`. Check `systemctl status systemd-resolved` and `resolvectl status`.                          |
| Second `site.yml` run reports `changed > 0`           | A non-idempotent task fired. Most likely `tailscale up` ran twice; verify `tailscale_already_up` was evaluated correctly (see `configure.yml`). |
| `tailscaled` is not bound to the configured UDP port  | The systemd drop-in was not loaded. `sudo systemctl daemon-reload && sudo systemctl restart tailscaled`.                                         |

## Security posture

- **Secrets management.** Auth keys and other sensitive values are stored only
  in `ansible-vault` encrypted files. `.vault_pass` is gitignored.
- **Privilege escalation.** The play does not set `become` globally; it is
  enabled per-task, only on the subset of tasks requiring root.
- **Firewall changes.** Exactly one UDP port is opened, using the
  `ansible.posix.firewalld` module. The zone is discovered at runtime.
- **System integrity checks.** The default route and `/etc/resolv.conf` are
  snapshotted before apply and verified unchanged after apply.
- **Upstream packaging.** The Tailscale package is installed from the vendor's
  signed Fedora repository; the GPG key is verified on both metadata and
  package signatures (`gpgcheck=1`, `repo_gpgcheck=1`).

## Development

### Linting

The project targets the `production` profile of [ansible-lint](https://ansible.readthedocs.io/projects/lint/).
Because some distributions ship an `ansible-core` older than what recent
`ansible-lint` releases require under current Python versions, a project-local
virtualenv is the most reliable invocation:

```bash
python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install 'ansible-core>=2.20' 'ansible-lint>=25'
.venv/bin/ansible-lint
```

Deploys continue to use the system `ansible-playbook`; the venv is for lint only.

### Adding a role

1. `mkdir -p roles/<role>/{defaults,tasks,handlers,meta,vars,templates}`
2. Populate `defaults/main.yml` with tunables using deny-by-default values.
3. Write `tasks/main.yml`; scope `become: true` to individual tasks.
4. Add read-only assertions to a `tasks/verify.yml` file.
5. Add the role to `site.yml` and document it in this README.

### Conventions

- Every role is idempotent; a second apply must report `changed=0`.
- Secrets are declared in `defaults/main.yml` as empty strings and sourced from
  vault-resolved variables; preflight fails loudly on empty values.
- State-changing tasks that touch secrets set `no_log: true`.
- Check mode (`--check`) is supported; read-only facts that must run in check
  mode set `check_mode: false` explicitly.

## License

MIT. See role metadata in `roles/tailscale/meta/main.yml`.
