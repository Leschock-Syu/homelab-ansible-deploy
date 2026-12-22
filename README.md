# Ansible Homelab Deploy

[🇷🇺 Русская версия](README.ru.md)

[![Pipeline-Test](https://github.com/Leschock-Syu/homelab-ansible-deploy/actions/workflows/lint.yml/badge.svg)](https://github.com/Leschock-Syu/homelab-ansible-deploy/actions/workflows/lint.yml)

An Ansible playbook for automated provisioning and deployment of a Debian/Ubuntu home server from scratch: from installing essential CLI utilities and Docker Engine to generating secrets and launching the full infrastructure stack from [homelab-docker](https://github.com/Leschock-Syu/homelab-docker).

---

## What the Playbook Does (`DockerHomelab.yml`)

1. **Install Base Packages** (`neofetch`, `tmux`, `htop`, `curl`, `sudo`, `micro`, `git`) after updating the `apt` package cache.
2. **Verify `sudo` Privileges** — ensures the target user is a member of the `sudo` group.
3. **Deploy SSH Public Key** — copies your local public key (`ssh_public_key_path`) to `~/.ssh/authorized_keys` on the server for passwordless SSH authentication.
4. **Free Port 53 on Ubuntu** — disables `DNSStubListener` in `/etc/systemd/resolved.conf`, sets fallback upstream DNS (`1.1.1.1`, `8.8.8.8`), and repoints `/etc/resolv.conf` to `/run/systemd/resolve/resolv.conf` (skipped automatically on Debian) so AdGuard Home can bind to port `53`.
5. **Download Official Docker Script** (`https://docker.com`) to `/tmp/get-docker.sh`.
6. **Install Docker Engine & Docker Compose v2** (idempotent — skipped if `/usr/bin/docker` already exists).
7. **Configure Docker Permissions** — adds the user to the `docker` group for rootless CLI usage and resets the SSH connection so group changes apply immediately.
8. **Configure Docker Registry Mirrors** — copies `daemon.json` to `/etc/docker/daemon.json` and restarts the Docker daemon via a handler to bypass Docker Hub rate limits and regional restrictions.
9. **Clone Infrastructure Repository** — pulls `homelab-docker` into the user's home directory (`/home/<user>/homelab-docker`).
10. **Create Docker Network** — initializes the external virtual network `homelab_net`.
11. **Generate `.env` File** — renders variables from your local `secrets.yml` into the `env.j2` template and saves `.env` on the server with `0600` permissions.
12. **Deploy Containers** — brings up both the core stack and the included monitoring stack via `docker compose`.

---

## Requirements

* **Control Node (your PC):** `ansible` / `ansible-core` (Python 3) installed.
* **Managed Node (Target Server):** A clean Debian or Ubuntu installation with SSH access configured.
* **`community.docker` Collection:** The playbook relies on `community.docker.docker_network` and `community.docker.docker_compose_v2` and `ansible.posix`. If you are using a minimal `ansible-core` installation, install the collection before running:

```bash
ansible-galaxy collection install community.docker ansible.posix
```

*(You can check whether it is already installed with `ansible-galaxy collection list`.)*

---

## Repository Structure

* `DockerHomelab.yml` — the main playbook with detailed inline comments for each task.
* `ansible.cfg` — local Ansible configuration (default inventory path, disabled `.retry` files and host key checking).
* `hosts.ini.example` — inventory file template.
* `secrets.yml.example` — variables and secrets template.
* `env.j2` — Jinja2 template used to generate the final `.env` file on the server.
* `daemon.json` — Docker Hub registry mirrors configuration
* `.github/workflows/lint.yml` — GitHub Actions CI workflow running syntax checks and `ansible-lint` (`production` profile).

---

## Setup & Deployment

### 1. Clone the Repository

```bash
git clone https://github.com/Leschock-Syu/homelab-ansible-deploy
cd homelab-ansible-deploy
```

### 2. Configure Inventory and Secrets

Copy the configuration templates into working files (both are ignored by `.gitignore` and will not be committed):

```bash
cp hosts.ini.example hosts.ini
cp secrets.yml.example secrets.yml
```

Edit both files with your actual values:
* In **`hosts.ini`**, set your server's IP address and the SSH username (`ansible_user`).
* In **`secrets.yml`**, fill in your passwords, tokens, and the path to your local public SSH key (`ssh_public_key_path`).



### 3. Check Syntax & Lint (Optional)

```bash
ansible-playbook --syntax-check DockerHomelab.yml
ansible-lint
```

### 4. Run Deployment

**Option A — Standard Run** (if no separate `root` password was set during Debian installation and your user already has `sudo` access):

```bash
ansible-playbook DockerHomelab.yml -K
```
*(Enter your regular user's `sudo` password when prompted.)*

**Option B — Initial Run Without `sudo`** (if a separate `root` password was configured during Debian installation):

```bash
ansible-playbook DockerHomelab.yml --become-method=su -K
```
*(Enter the `root` password. The playbook will install `sudo` and add your user to the group automatically — all subsequent runs can use Option A.)*

> **Note:** On the **very first run** (before your SSH key is deployed), add `-k` to prompt for the SSH password (`-kK`). On all subsequent runs, `-k` is no longer needed.
