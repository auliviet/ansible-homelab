# HOMELAB AUTOMATION

Ansible setup for my personal machines. This repo is the source of truth:
any machine can be wiped and rebuilt from it plus a backup.

## Machines

| Host      | Hardware       | OS     | Purpose                                       |
| --------- | -------------- | ------ | --------------------------------------------- |
| mac       | MacBook M4     | macOS  | Daily machine and Ansible control node        |
| gandi-vps | Remote VPS     | Debian | Public server, runs Docker apps behind caddy  |
| # pi5     | Raspberry Pi 5 | Debian | NAS, backup target, media server              |
| # pi4     | Raspberry Pi 4 | Debian | Testing, local apps; first target for changes |
| # nuc     | Intel NUC      | Debian | Heavier local apps (not in use yet)           |

## How it works

- Playbooks run from the Mac over SSH (push model, no agents).
- Host names come from `~/.ssh/config` on the Mac.
- Variables live only in `inventory/`. Roles have no defaults.
- Secrets are kept in ansible-vault.
- Dotfiles configurations are pulled from a git repository `https://github.com/auliviet/dotfiles.git`
- Ansible prepares the servers with Docker and Caddy. Apps are deployed manually from the Mac.

## Layout

```
ansible.cfg             # Ansible settings (inventory path, output format, vault password script)
vault-pass.sh           # Prints ansible-vault password from MacOS keychain
requirements.yml        # Ansible collections this repo needs
inventory/
  hosts.yml             # Machines and groups
  group_vars/
    all/vars.yml        # Variables for every machine
    all/vault.yml       # Encrypted secrets (password hash, sudo password)
    mac.yml             # Variables for MacOs
    servers.yml         # Variables for Debian servers
    public_servers.yml  # Overrides for public servers
  caddy/
    <server>.Caddyfile  # Routing table per server
playbooks/
  configure-mac.yml     # Configure Mac host
  configure-servers.yml # Configure Debian servers
  patch-servers.yml     # Upgrade packages and reboot Debian servers
  patch-mac.yml         # Upgrade homebrew formulae and App Store apps
roles/
  caddy/                # Reverse proxy on every server
  common/               # Base steps for Debian (user, SSH, timezone, default packages)
  docker/               # Docker engine and compose for web servers
  dotfiles/             # Dotfiles, preferences and configs
  hardening/            # Security settings
  local_ai/             # Ollama and Pi Code for self-hosted AI
  macos_apps/           # Apps for MacOs
  macos_defaults/       # Default settings for MacOS
services/               # Third-party services managed via Docker Compose. Not deployed via Ansible
MANUAL-STEPS.md         # Steps that can't be automated
```

## Getting started

First follow `MANUAL-STEPS.md`.
Run every command from the repo root, so Ansible picks up `ansible.cfg`.

```bash
# Install Ansible requirements. Required once, and after editing requirements.yml
ansible-galaxy collection install -r requirements.yml --upgrade

# Show groups and hosts
ansible-inventory --graph

# Check Ansible can reach every host
ansible all -m ansible.builtin.ping

# Configure the mac: dry run first, then apply
# Sign in to App Store first (see MANUAL-STEPS.md)
ansible-playbook playbooks/configure-mac.yml --check --diff
ansible-playbook playbooks/configure-mac.yml

# First run on a new VPS with debian provided user: dry run first, then apply
# (Hardening blocks subsequent access from provided users after first run)
ansible-playbook playbooks/configure-servers.yml --limit <target-host> --check --diff -u debian
ansible-playbook playbooks/configure-servers.yml --limit <target-host> -u debian

# Next runs don't need '-u debian'
ansible-playbook playbooks/configure-servers.yml --limit <target-host>
```

## Apps

Ansible prepares the server by installing Docker and Caddy.
Each app is deployed manually from the Mac, from the app's own folder.
Images are built on the server to ensure compatibility with the architecture.

Two kinds of app are deployed the same way:

- **Own apps** live in their own repos, with a `compose.yml` and a `Dockerfile`.
- **Services** are third-party apps that live in `services/<name>/` in this repo.
  See `services/README.md`

### Routing with Caddy

Each server has its own Caddyfile, `inventory/caddy/<server>.Caddyfile`.
It defines which domain goes to which local port. Caddy is the only service listening on port 80 and 443.

- Public servers get HTTPS certificates automatically.
- Local servers use plain HHTP

```
whoami.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

### Adding an app

1. Pick a free local port.
2. Write the app's `compose.yml`.
3. For public apps, createt the DNS A record and wait for propagation.
4. Deploy with:

```bash
docker -H ssh://<server> conpose up -d --build
```

`<server>` is the host name from `~/.ssh/config` and should match `inventory/hosts.yml`.

5. Add its block and port to the server's Caddyfile.
6. Run the `configure-servers.yml` playbook.

### Editing an app

1. Edit the compose file and deploy again.
2. Then run the `configure-servers.yml` playbook.

### Removing an app

1. Stop the container(s) by running the below from the folder the app `compose.yml` is in:

```bash
docker -H ssh://<server> compose down
```

2. Remove the volumes by hand:

```bash
docker H ssh://<server>  volume rm <name>
```

3. Delete its block from the server's Caddyfile.
4. Then run the `configure-servers.yml` playbook.

### Rules for every app

- App must have a compose.yml located in the root directory.
- Pin the image tag, never `latest`.
- Publish ports on `127.0.0.1:PORT` to avoid Docker bypassing ufw.
- Use named volumes with an explicit `name`.
- Secrets must be kept in `.env` next to the compose file.

## Common commands

```bash
# View or edit ansible-vault secrets
ansible-vault view inventory/group_vars/all/vault.yml
ansible-vault edit inventory/group_vars/all/vault.yml

# Check the code
ansible-lint playbooks/<playbook>.yml

# Upgrade Debian servers
ansible-playbook playbooks/patch-servers.yml

# Upgrade Mac
ansible-playbook playbooks/patch-mac.yml
```

No `-J` or `-K` needed. Vault password comes from the keychain (`vault-pass.sh`)
and sudo password is stored in the vault.

## Rules

- Dry run first: `--check --diff`.
- Run twice. The second run should report `changed=0`
- Tag known-good states: `git tag YYYY-MM-stable`.
