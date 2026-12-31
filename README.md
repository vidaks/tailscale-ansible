# tailscale-ansible

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![CI](https://github.com/vidaks/tailscale-ansible/actions/workflows/ci.yml/badge.svg)](https://github.com/vidaks/tailscale-ansible/actions/workflows/ci.yml)
[![ansible-core](https://img.shields.io/badge/ansible--core-2.15%2B-blue.svg)](https://docs.ansible.com/)

An Ansible role that installs and configures [Tailscale](https://tailscale.com/) on Fedora with deny-by-default settings. It works with Tailscale's hosted control plane or a self-hosted [Headscale](https://headscale.net/) server (such as [headscale-ansible](https://github.com/vidaks/headscale-ansible)).

## Features

- **Official packages:** installs from Tailscale's Fedora repository and verifies the GPG signatures of packages and repository metadata.
- **DNS and routes stay unchanged:** sets `--accept-dns=false` and `--accept-routes=false`, and stops with an error if `/etc/resolv.conf` or the default route changed during the run.
- **No inbound connections:** `--shields-up` blocks connections from tailnet peers until you turn it off.
- **One open port:** the firewall change on a client is a single UDP port.
- **Routing is opt-in:** an exit node or subnet router also gets IP forwarding, `tailscale0` in the firewalld `trusted` zone, masquerade and a forwarding policy.
- **Protected credentials:** the auth key comes from Ansible Vault, and tasks that handle it use `no_log`.
- **Status without sudo:** `--operator=<user>` lets one local account run `tailscale` commands.

## Requirements

Control node: `ansible-core` 2.15 or newer and the collections in `requirements.yml`.

Managed node: Fedora with `firewalld` as the active firewall manager, Python 3 and an account with `sudo`. Each task escalates on its own, so the play has no `become`.

## Quick Start

Run these steps on the control node:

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

Store the passphrase in a password manager. If lost, encrypted vault contents cannot be recovered.

### 3. Create the inventory

```bash
cat > inventory.ini <<'EOF'
[tailscale_nodes]
node1 ansible_host=<ip-or-hostname> ansible_user=<user>
EOF
```

To manage the current machine, use `ansible_connection=local`. For a remote host, connect once with `ssh` and accept its host key, because Ansible refuses a host with an unknown key.

`inventory.ini`, `group_vars/` and `host_vars/` are gitignored. Keep real hostnames, domains and addresses there.

### 4. Override role defaults (optional)

```bash
mkdir -p group_vars/all
cat > group_vars/all/vars.yml <<'EOF'
---
tailscale_listen_port: 41641
# tailscale_login_server: "https://headscale.example.com"
EOF
```

See [Role variables](#role-variables) for available settings.

### 5. Generate an auth key

- **Hosted Tailscale:** Create a pre-authorized, single-use, non-ephemeral key in the [admin console](https://login.tailscale.com/admin/settings/keys). Set a short lifetime.
- **Headscale:** Generate a pre-auth key on the coordinator (`headscale preauthkeys create --user <id> --expiration 24h`).

### 6. Encrypt the auth key

```bash
ansible-vault create group_vars/all/vault.yml
```

Add your key to the file:

```yaml
tailscale_authkey: tskey-auth-XXXXXXXXXXXXXXXXXXXXXXXXXX
```

### 7. Apply the playbook

```bash
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
ansible-playbook verify.yml
ansible-playbook site.yml                   # must report changed=0
```

## Role Variables

`tailscale_authkey` is required and belongs in the encrypted `group_vars/all/vault.yml`. The others have defaults in `roles/tailscale/defaults/main.yml`. Override them in `group_vars/all/vars.yml` or `host_vars/<hostname>.yml`:

| Variable | Default | Description |
|---|---|---|
| `tailscale_listen_port` | `41641` | UDP listen port. Values below 1024 are rejected. Ports in 49152 to 65535 are recommended. |
| `tailscale_login_server` | `""` | Coordination server URL. Empty uses hosted Tailscale; use an `https://` URL for Headscale. It applies only when the node logs in, so log out first to change it. |
| `tailscale_operator_user` | `{{ ansible_user_id }}` | Local account permitted to run `tailscale` commands without sudo. |
| `tailscale_hostname` | `{{ inventory_hostname_short }}` | Machine name displayed in the tailnet admin console. |
| `tailscale_firewalld_zone` | `""` | Firewalld zone. Empty string auto-discovers the zone assigned to the default-route interface. |
| `tailscale_accept_routes` | `false` | Accept subnet routes advertised by peer nodes. |
| `tailscale_accept_dns` | `false` | Allow Tailscale to modify host DNS settings. |
| `tailscale_advertise_exit_node` | `false` | Advertise this node as an exit node. Enables forwarding and required firewall rules. |
| `tailscale_advertise_routes` | `[]` | List of subnet CIDRs to advertise. Non-empty lists enable routing settings. |
| `tailscale_ssh` | `false` | Enable Tailscale SSH. Kept false so OpenSSH manages host access. |
| `tailscale_shields_up` | `true` | Block all inbound connections from tailnet peers until explicitly allowed. |
| `tailscale_reset_on_first_run` | `false` | Pass `--reset` to the initial `tailscale up` command. Clears previous daemon configuration. |
| `tailscale_repo_name` | `tailscale-stable` | DNF package repository name. |
| `tailscale_repo_baseurl` | `https://pkgs.tailscale.com/stable/fedora/$basearch` | Package repository URL. |
| `tailscale_repo_gpgkey` | `https://pkgs.tailscale.com/stable/fedora/repo.gpg` | GPG key URL for package and repository validation. |

## Usage

`site.yml` applies the role to the group `tailscale_nodes`. To set options in your own playbook:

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

```bash
ansible-playbook verify.yml
```

The playbook changes nothing and can run at any time. It checks that the node is running and online, that the UDP port is open in the firewalld zone, and that `tailscaled` listens on it. `site.yml` runs the same checks, and also compares the default route and `/etc/resolv.conf` with their state before the run.

## Rollback

To disconnect from the tailnet and keep the software:

```bash
sudo tailscale down
```

To remove Tailscale completely:

```bash
IFACE="$(ip -json route show default | python3 -c 'import json,sys;print(json.load(sys.stdin)[0]["dev"])')"
ZONE="$(firewall-cmd --get-zone-of-interface="$IFACE")"
PORT=<configured tailscale_listen_port>

sudo systemctl disable --now tailscaled
sudo dnf remove -y tailscale
sudo firewall-cmd --zone="$ZONE" --remove-port="$PORT/udp" --permanent
sudo firewall-cmd --zone="$ZONE" --remove-port="$PORT/udp"
sudo rm -f /etc/yum.repos.d/tailscale-stable.repo
sudo rm -rf /etc/systemd/system/tailscaled.service.d
```

On nodes acting as exit nodes or subnet routers, remove routing configuration:

```bash
sudo firewall-cmd --zone=trusted --remove-interface=tailscale0 --permanent
sudo firewall-cmd --zone=trusted --remove-interface=tailscale0
sudo firewall-cmd --zone="$ZONE" --remove-masquerade --permanent
sudo firewall-cmd --zone="$ZONE" --remove-masquerade
sudo firewall-cmd --permanent --delete-policy=tailscale-egress
sudo rm -f /etc/sysctl.d/99-tailscale.conf
```

The live policy and IP forwarding stay active until the next reboot. Do not run `firewall-cmd --reload` on a host with Podman: it drops the runtime rules that containers need.

## Auth Key Rotation

1. Revoke the old key in the admin console or with `headscale preauthkeys expire`.
2. Generate a new pre-authorized key with matching tags.
3. Run `ansible-vault edit group_vars/all/vault.yml` and update `tailscale_authkey`.
4. Run `sudo tailscale logout` on the managed node.
5. Run `ansible-playbook site.yml`. The role logs in with the new key.

## Troubleshooting

| Issue | Resolution |
|---|---|
| `tailscale_authkey is empty` during preflight | Verify that `.vault_pass` exists and decrypts `group_vars/all/vault.yml`. |
| `Resolved firewalld zone is empty` | Assign a firewalld zone to your default network interface, or set `tailscale_firewalld_zone` explicitly. |
| Default route changed after apply | Run `sudo tailscale down` immediately and check routing tables with `ip route show table all`. |
| `/etc/resolv.conf changed` | Check `systemctl status systemd-resolved` and find what else manages DNS. |
| `tailscaled` is not listening on the configured port | Run `sudo systemctl daemon-reload && sudo systemctl restart tailscaled` to reload systemd drop-ins. |
| Peers cannot establish new connections through exit node | Check that `tailscale0` is in the firewalld `trusted` zone, that `net.ipv4.ip_forward` is `1`, and that the coordinator approved the route. |

## Development

```bash
ansible-lint
ansible-playbook site.yml --syntax-check
```

## Contributing

Contributions and issue reports are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) for guidelines. Report security issues according to [SECURITY.md](SECURITY.md).

## License

This project is licensed under the [MIT License](LICENSE).
