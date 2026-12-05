# Configure User Settings on Ubuntu Server/Desktop 24.04

This playbook applies user-specific configurations on an **Ubuntu Server/Desktop 24.04**, including **GNOME settings, favorite applications, developer packages, Git setup, and customizations**.

#
### 1. Run the User Setup Playbook

Execute the following command in the terminal of the **target machine**:

```bash
ansible-playbook setup_user.yml
```

```bash
ansible-playbook setup_user.yml -e "inventory_hosts=desktop"
```

### 2. Tasks Performed

### System Customization
- Sets up the **dark theme** as the system default.
- Adds **favorite applications to the Dock** and adjusts Dock settings.

### Software and Package Management
- Loads OS-specific package vars and installs user packages (including **Git**, **Podman**, and **podman-compose**).
- Configures **Git** global settings using prompted `git_user_name` and `git_user_email`.
- Installs and configures the **libsecret** Git credential helper.
- Deploys the VSCode `settings.json` and `keybindings.json` files.
- Installs and manages **VSCode extensions** for development.
- Imports configured certificates into the user NSS database when `nssdb_certificates` is defined.

### Git Repository Management
- Ensures all required **Git directories exist**.
- Clones essential **Git repositories** for:
  - **Homelab infrastructure**
  - **Ansible playbooks**
  - **Packer templates**
  - **Terraform modules**
  - **Spring Boot projects**
  - **Docker images**
  - **Custom projects and services**

### Cleanup and Reboot
- Removes **unnecessary packages**.
- Checks whether a **reboot is required** and reboots when needed.

[Go Back](../../README.md)

#
### Created by:

1. Luciano Sampaio.
