# Security Policy

## Supported Versions

Only the latest commit on branch `main` receives security updates.

## Reporting a Vulnerability

Report security vulnerabilities privately rather than in public issues:

- Open a private report through GitHub [Security Advisories](https://github.com/vidaks/tailscale-ansible/security/advisories/new).
- If that channel is unavailable, open an issue requesting private contact instructions without including vulnerability details.

## Security Architecture

- Credentials: Keep `tailscale_authkey` in `group_vars/all/vault.yml`, encrypted with Ansible Vault. Tasks that handle the key need `no_log: true`. Use pre-authorized, single-use keys with a short lifetime.
- Git: Keep hostnames, domains and addresses in gitignored files (`group_vars/`, `host_vars/`, `inventory.ini`, `.vault_pass`). Tracked files contain placeholders only.
- Defaults: `tailscale_shields_up` is on. Accepted routes, accepted DNS, exit-node advertising and Tailscale SSH are off.
- Exit nodes and subnet routers: Turning on either enables kernel forwarding, puts `tailscale0` in the firewalld `trusted` zone, enables masquerade and accepts forwarded traffic from that zone to every other zone. Use it only on a host that is meant to route.
- Firewall: The role never runs `firewall-cmd --reload`, which drops the runtime rules that containers need.
