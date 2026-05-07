# Provision Ubuntu Server/Desktop 24.04

This role provisions an **Ubuntu Server/Desktop 24.04** with base packages, system configuration, network tuning, and baseline host security settings.

#
### 1. Run the Provisioning Playbook

Execute the following command in the terminal of the **target VM**:

```bash
ansible-playbook provision.yml -e "inventory_hosts=desktop"
ansible-playbook provision.yml -e "inventory_hosts=desktop" -e "password_id=user"
```

### 2. Tasks Performed

### Personal Environment (`personal_config`)
- Configures local storage/LVM when `vgs` is defined.
- Installs global APT packages from OS-specific vars.
- Installs global pipx packages.
- Installs required Ansible Galaxy collections.
- Installs VS Code from the Microsoft APT repository.

### Base System (`base_config`)
- Configures system timezone from `system_settings.timezone`.
- Configures NTP servers from `system_settings.ntp_servers`.

### Network and Boot (`system_tuning`)
- Enables predictable network interface names.
- Optionally disables IPv6 using tag `ipv6_disable`.
- Configures GRUB boot menu timeout from `system_settings.grub_timeout`.

### Security Baseline (`security`)
- Installs Fail2ban.
- Deploys Fail2ban jail files from `fail2ban_jails`.
- Installs and enables UFW with default policies from `system_settings.ufw`.
- Applies UFW rules from `system_settings.ufw.rules`.

[Go Back](../../README.md)

#
### Created by:

1. Luciano Sampaio.
