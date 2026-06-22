# Ansible Nginx Web Server Setup

> Provision, configure, and harden Nginx web servers across multiple hosts with an idempotent Ansible playbook and reusable role.

## 📌 Overview
This project uses Ansible to fully automate the provisioning of Nginx web servers. From a single control node it connects over SSH to every host in the `webservers` group and, idempotently:

- Updates the package cache (auto-detecting `apt` vs `yum`).
- Installs Nginx via the generic `ansible.builtin.package` module.
- Creates the document root and deploys a styled sample landing page.
- Renders a virtual host configuration into `/etc/nginx/conf.d/` from a Jinja2 template.
- Enables and starts the Nginx service.
- Configures the host firewall (UFW on Debian/Ubuntu, firewalld on RedHat/CentOS) to allow only the required TCP ports.
- Validates the Nginx configuration with `nginx -t` before reloading.

Everything is driven by handlers and `notify`, so services are only reloaded when configuration actually changes — re-running the playbook on an already-configured fleet results in zero changes.

## 🏗️ Architecture
![Architecture](architecture.svg)

## 🛠️ Tech Stack
- **Ansible** — configuration management and orchestration
- **Nginx** — web server / reverse proxy
- **Jinja2** — templating for vhost config and the landing page
- **UFW / firewalld** — host-based firewall management
- **Linux** — Debian/Ubuntu and RedHat/CentOS targets
- **SSH** — agentless transport

## ✅ Prerequisites
- Ansible 2.12+ installed on the control node
- The `community.general` and `ansible.posix` collections (for `ufw` and `firewalld` modules)
- SSH access to the managed nodes with a `sudo`-capable user
- Python 3 present on the managed nodes
- Inventory updated with your real hosts in `inventory.ini`

Install the required collections:

```bash
ansible-galaxy collection install community.general ansible.posix
```

## 🚀 How to Run
Check tooling versions:

```bash
ansible-galaxy --version
ansible --version
```

Validate the playbook syntax:

```bash
ansible-playbook -i inventory.ini site.yml --syntax-check
```

Do a dry run (no changes applied):

```bash
ansible-playbook -i inventory.ini site.yml --check
```

Run the playbook for real:

```bash
ansible-playbook -i inventory.ini site.yml
```

## 💡 Skills Demonstrated
- Authoring reusable Ansible **roles** with `defaults`, `tasks`, `templates`, and `handlers`
- **Idempotent** configuration management using FQCN modules (`ansible.builtin.*`)
- Cross-distribution logic with `block` / `when` based on `ansible_os_family`
- Templating dynamic config and content with **Jinja2**
- Service orchestration via **handlers** and `notify` with config validation gates
- Host firewall hardening with **UFW** and **firewalld**
- Inventory and `ansible.cfg` configuration best practices

---
**Author:** Vivek Pandey — Cloud/DevOps Engineer
