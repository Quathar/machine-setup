# machine-setup

An Ansible playbook that sets up a fresh Ubuntu machine: installs apps, copies my configs, and configures the
shell. One command instead of a hundred clicks.

## 🧰 What it does

Running `setup.yml` goes through a set of roles (one per app). Each role installs and configures that app.
Steps that are already done are skipped, so it's safe to run again.

## 📦 What it installs

| Role | What you get |
| --- | --- |
| `base` | Basics: `curl`, `gpg`, `vim`, `htop`, `openssl`, Java 25 JDK |
| `zsh` | Zsh + Oh My Zsh, enabled plugins (`git`, `zsh-autosuggestions`, `zsh-syntax-highlighting`), aliases, Oh My Posh theme, Meslo Nerd Font, and Ptyxis font set to `MesloLGM Nerd Font Mono` |
| `gnome_terminal` | Dracula GNOME Terminal theme (finish it manually, see below) |
| `wake_on_lan` | Enables Wake-on-LAN (`magic` packet) persistently via NetworkManager for the primary wired interface (and applies it now) |
| `git` | Git + my `.gitconfig` |
| `github_desktop` | GitHub Desktop |
| `bitwarden` | Bitwarden desktop (pinned version, SHA-256 checked) |
| `filen` | Filen desktop (pinned version, SHA-256 checked) |
| `brave` | Brave Browser (from Brave's APT repo, always latest) |
| `docker` | Docker Engine + Compose, and adds your user to the `docker` group |
| `vscode` | VS Code + settings/keybindings + `Vue` and `Java` profiles |
| `opencode` | OpenCode CLI (and adds it to `PATH` in `.zshrc`) |
| `qpdf` | `qpdf` + a `pdf-encrypt` command that encrypts PDFs in the current folder into `./encrypted` |
| `node` | fnm (Fast Node Manager), latest LTS Node.js, and global `pnpm` (with fnm wired into Zsh) |
| `sqlite` | `sqlite3` + Letos (SQLiteStudio, pinned AppImage) with a `sqlitestudio` command |

## ✅ Requirements

- **Ubuntu.** Tested on 24.04 and intended for 26.04 LTS. The Docker repo uses your Ubuntu codename
  automatically, so it follows your release.
- **Ansible.**
- Run it as your **normal user**, not as root (it refuses to run as root).

Install Ansible:

```bash
sudo apt update
sudo apt install ansible
```

## 🚀 Usage

From inside this folder:

```bash
ansible-playbook setup.yml --ask-become-pass
```

It asks for your sudo password once, only for steps that need admin rights.

Do not use `sudo ansible-playbook ...`.

### Ubuntu 25+

On Ubuntu 25.04+ the default `sudo` implementation changed (sudo-rs). If Ansible fails to escalate
privileges, run the playbook with the traditional sudo binary instead:

```bash
ansible-playbook setup.yml -K -e "ansible_become_exe=/usr/bin/sudo.ws"
```

(`-K` is the same as `--ask-become-pass`.)

## 🎉 After it finishes

1. Install the GNOME Terminal theme:
   ```bash
   ~/.local/src/dracula-gnome-terminal/install.sh
   ```
2. Log out and back in so Zsh and the `docker` group take effect.
3. Open VS Code once; the `Vue` and `Java` profiles are already there.

## 🔢 Updating app versions

Bitwarden and Filen are pinned. Edit both files and change the `version` and its matching `sha256`:

- `roles/bitwarden/defaults/main.yml`
- `roles/filen/defaults/main.yml`

The SHA is the file's fingerprint. If it doesn't match the download, Ansible stops (that's the safety check).
Get the new SHA from the release on GitHub (each asset lists a `sha256:` digest, or there's a `.sha256.txt`).

Brave is not pinned; it always installs the latest from its APT repo.

## 🆘 Troubleshooting

- **"Run this playbook as your normal user, not with sudo."**
  You used `sudo`. Run without it and add `--ask-become-pass`.
- **Privilege escalation fails on Ubuntu 25+.**
  Ubuntu 25.04+ may use `sudo-rs` by default, which can break Ansible's become. Re-run with the
  traditional sudo binary: `ansible-playbook setup.yml -K -e "ansible_become_exe=/usr/bin/sudo.ws"`.
- **Checksum / SHA error.**
  The `version` and `sha256` don't match. Check both values in that role's `defaults/main.yml`.
- **Download 404.**
  The version doesn't exist or the file was renamed. Check the GitHub releases.
  Bitwarden renamed files in `2026.11.0`: `oss-...` is the open-source build, `bit-...` is commercial.

## ⚠️ Warning

This installs software and changes system settings. It does not back anything up. It's meant for a fresh
machine. Read it before running, use at your own risk.
