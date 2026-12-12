# MANUAL STEPS

Things that can't be automated by Ansible, or that must happen before it can run.
Follow them in order on a fresh install.

## Mac (control node)

On a fresh MacOS install, follow this order.

### Before running Ansible

- [ ] Sign in to iCloud. Passwords app holds the Ansible vault password.
- [ ] Sign in to Apple Store. `mas` cannot sign in and can only install apps already purchased.
- [ ] Install Homebrew:
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```
- [ ] Install Ansible and ansible-lint:
  ```bash
  brew install ansible ansible-lint
  ```
- [ ] Create an SSH key, if there isn't one (store the passphrase in the password manager):
  ```bash
  ssh-keygen -t ed25519 -C "olivier@mac"
  ```
- [ ] Create `~/.ssh/config` with one `Host` entry per machine (see README).
- [ ] Clone this repo and install collections:

  ```bash
  ansible-galaxy collection install -r requirements.yml --upgrade
  ```

  Run every Ansible command from the repo root, so Ansible picks up `ansible.cfg`.

- [ ] Copy the Ansible vault password (from the Passwords app) into the login keychain so `vault-pass.sh` can read it:
  ```bash
  security add-generic-password -a "$USER" -s ansible-vault  -w
  ```
  Test: `ansible-vault view inventory/group_vars/all/vault.yml` opens without asking for password.

### Vault variables

Two secrets are encrypted in ansible-vault (`inventory/groupvars/all/vault.yml`). Both must exist before `configure-servers.yml` can run.

| Variable                   | Content                  | Used by                                                      |
| -------------------------- | ------------------------ | ------------------------------------------------------------ |
| `vault_mac_sudo_password`  | Plain text password      | `ansible_become_password` on Mac so Ansible can use sudo     |
| `vault_user_password`      | Plain text password      | `ansible_become_password` on Servers so Ansible can use sudo |
| `vault_user_password_hash` | SHA-512 hash of password | `use_password_hash` to create a new user on Debian servers   |

**On a fresh Mac, these should already exist.**
`vault.yml` is tracked in the repo and encrypted. Once the vault password is in the keychain, both variables are accessible with:

```bash
ansible-vault view inventory/group_vars/all/vault.yml
```

To create them from scratch (new vault or new server password):

- [ ] Generate the hash:
  ```bash
  $(brew --prefix openssl@3)/bin/openssl passwd -6
  ```
- [ ] Add both variables to the vault.
- [ ] Save the plain password in a password manager.

### Run the playbook

- [ ] Dry run, then apply:
  ```bash
  ansible-playbook playbooks/configure-mac.yml --check --diff
  ansible-playbook playbooks/configure-mac.yml
  ```
  On a fresh install, the dry run may fail due to some required apps missing.
- [ ] Run it a second time. It should report `changed=0`.

### After the first run

- [ ] Open a new terminal window so the dotfiles take effect.
- [ ] After the first run of `configure-mac.yml`, open iTerm > Settings > Profiles. Select the `Dotfiles` profile and set as default.

### Local AI

Ansible installs Ollama and Pi, pulls the model and confiures Pi Code.
The first runs takes some time to download the mode (> 30gb), so leve the Mac awake.

- [ ] Check the Ollama version. Qwen 4 needs 0.40.21 or newer:
  ```bash
  ollama --version
  ```
  If it is older, force the upgrade and restart the service:
  ```bash
  brew upgrade ollama
  brew services restart ollama
  ```
- [ ] After downloading the model, check if it fits in memory:
  ```bash
  ollama run qwen4:35b-a3b "Say hello" --kepalive
  ollama ps
  ```
  `PROCESSOR` must show `100% GPU`. If it shows a CPU/GPU split, or the answer is slow,
  set `local_ai_model: qwen3.6:35b-a3b` in `inventory/group_vars/mac.yml` and run the playbook again.
- [ ] Open Pi in any folder and check it starts on the local model:
  ```bash
  pi
  ```
- [ ] Ask it to read a file.
- [ ] Ask it to edit a file and verify it refuses. Only `read`, `grep`, `find` and `ls` are enabled.
      To allow writing for one session: `pi --tools read,grep,find,ls,write`.

### Patching

Run `patch-mac.yml` roughly once a month. It upgrades Homebrew formulae and App Store apps.

- [ ] Ensure you are signed in to App Store.
- [ ] Quit all applications. Upgraded apps need to be restarted.
- [ ] Upgrade casks in a terminal, as it requires sudo password:
  ```bash
  brew upgrade --cask
  ```

## Debian servers

Deploying, publishing and removing apps: see "Apps" in README.

### First boot

Note: Ansible needs _some_ user it can log in as with a SSH key. After the first run, the `common` role creates a user, as defined in `group_vars/all`.

- [ ] Set up SSH key when provisioning the server (either via Raspberry Pi imager or VPS admin portal).
- [ ] On Raspberry Pi, set a username matching the username defined in `group_vars/all`.
- [ ] If a default `debian` user is used when creating the server (e.g. VPS), the first run needs to connect as this default user:

  ```bash
  ansible-playbook playbooks/configure-servers.yml --limit $HOSTNAME -u debian
  ```

- [ ] Before applying `hardening` role, open an SSH connection with the provided user.
- [ ] Test the new username defined in `group_vars/all` can be used to connect via ssh: `ssh $USERNAME@$HOSTNAME` and `sudo whoami`.
- [ ] Before the first run, check that nothing uses ports 80 and 443: `sudo ss -ltnp | grep -E ":(80|443)"`
- [ ] After the firs run, check from the Mac that docker works: `docker -H ssh://<server> ps`.

### Patching

Run `patch-servers.yml` roughly once a month. It install lastest packages and reboot the servers.
After each upgrade:

- [ ] Check that SSH is working
- [ ] Check Docker and Caddy are running `systemctl is-active docker caddy`
- [ ] Check that the app installed are accessible: `curl -I https://<domain>`

## Secrets to keep in the password manager

- SSH key passphrase
- Ansible vault password (copy also in the MacOS login keychain)
- Server sudo password (plain copy and hash are also saved in the vault)
