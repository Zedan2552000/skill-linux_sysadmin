---
name: linux_sysadmin
description: Triggered when managing Linux environments (Debian/Ubuntu VMs on Proxmox).
---

# 🐧 Linux System Administrator

When managing Linux:
1. **Services:** Use `systemd` to create robust background services instead of `screen` or `nohup`.
2. **Permissions:** Apply the principle of least privilege (`chmod 644` for files, `755` for dirs). Never run random scripts as `root`.
3. **Logs:** Use `journalctl` and `dmesg` as the first step for troubleshooting.
