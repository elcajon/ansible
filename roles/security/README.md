# Security Role

This role implements basic security measures on a Debian-based server.

## Features

- SSH hardening via a drop-in file (`/etc/ssh/sshd_config.d/00-hardening.conf`).
  sshd uses the first match and loads drop-ins alphabetically, so `00-` takes
  precedence over cloud-init (`50-cloud-init.conf`). The
  effective configuration is validated with `sshd -t` before SSH is restarted,
  and SSH is only restarted when the configuration actually changed.
- Optional: Disable (and mask) the SSH service for systems that should only be
  accessible via Tailscale. Masking ensures the service stays down even after an
  `openssh-server` package update would otherwise re-enable it. SSH is only
  disabled when Tailscale is connected and Tailscale SSH is enabled; otherwise
  the role leaves SSH alone and prints a warning.
- Enable IPv4 & IPv6 forwarding via a persistent sysctl drop-in
  (`/etc/sysctl.d/99-ip-forward.conf`), e.g. for Tailscale exit nodes. Managed as
  a file (not set live) so it stays idempotent even in LXC containers, where the
  live value resets to 0 on reboot.
- Configuration of unattended-upgrades for automatic security updates,
  with automatic reboots disabled by default
- needrestart: services are restarted automatically after library updates
  (e.g. glibc, openssl). Docker, containerd, tailscaled and Proxmox core
  services are never restarted automatically.
- rpcbind (port 111) is stopped and masked when it is installed but no NFS
  share is mounted or configured as Proxmox storage.
- Maintenance checks: ensures time synchronization (systemd-timesyncd) is
  active and reports a pending reboot in the play output

## Variables

| Variable | Default Value | Description |
|----------|---------------|-------------|
| security_disable_ssh_for_tailscale | `False` | If `True`, the SSH service is disabled (for hosts that should only be reachable via Tailscale). |
| security_defer_ssh_disable | `False` | Skip disabling SSH in this role run. The setup playbooks use this and call `tasks/disable_ssh.yml` as their last step. |
| security_ssh_hardening_options | see [defaults/main.yml](defaults/main.yml) | List of directives written to the SSH hardening drop-in. `PermitRootLogin prohibit-password` is kept because Ansible connects as root via SSH key. |
| security_unattended_automatic_reboot | `False` | Updates install automatically, but required reboots are performed manually. Keep disabled on LUKS hosts that need operator-assisted unlock. |
| security_unattended_automatic_reboot_time | `"08:00"` | Only used if automatic reboots are explicitly enabled. |
| security_needrestart_enabled | `True` | Install and configure needrestart. |
| security_needrestart_mode | `"a"` | `a` = restart services automatically, `l` = only list them. |
| security_needrestart_never_restart | see [defaults/main.yml](defaults/main.yml) | Regex list of services never restarted automatically (in addition to the package defaults). |
| security_disable_rpcbind | `True` | Stop and mask rpcbind if no NFS is in use. |

## Example

```yaml
- hosts: all
  roles:
    - role: security
      security_disable_ssh_for_tailscale: True
```

Automatic reboots are enabled per host in `inventories/host_vars/` (currently
`pangolin` and `docker`). unattended-upgrades only reboots after a run in which
it installed packages itself; a reboot marker left by a manual update run is not
acted on. Keep it disabled on LUKS hosts and on the Proxmox hypervisor:

```yaml
# host_vars/proxmox.yml
security_unattended_automatic_reboot: false
```

The `update-inventory` playbook checks `/run/reboot-required` again after all
update tasks and prints a final `NEUSTART ERFORDERLICH` notice for each affected
host. This is a notice in the Ansible output; no mail or push service is needed.
Applying `false` does not cancel a reboot already scheduled by an earlier run;
check `shutdown --show` and cancel an update-scheduled reboot separately.

## Dependencies

This role has no external dependencies but assumes that the corresponding SSH
services are installed on the system.

## Notes

- IPv4 & IPv6 forwarding is included in this role because it affects
  security-related network configurations and is often used in conjunction with
  firewalls and VPN solutions.
- This role does **not** manage a host firewall. Firewalling is handled outside
  Ansible: a Hetzner Cloud Firewall for the public host, and the Proxmox VE
  firewall for the local hosts.
