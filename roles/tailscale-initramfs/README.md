# Tailscale Initramfs Role

This role keeps Tailscale inside the initramfs up to date on hosts that unlock
their encrypted root disk remotely over Tailscale SSH
([darkrain42/tailscale-initramfs](https://github.com/darkrain42/tailscale-initramfs)).

The initramfs contains a copy of the Tailscale binaries and an auth key. Neither
is refreshed by a normal Tailscale update, so an outdated copy would only show
up at the next reboot, when the host can no longer be unlocked.

## Features

- Skips every host without `/etc/tailscale/initramfs/config`
- Writes the auth key from 1Password into that file
- Installs `/usr/local/sbin/tailscale-initramfs-refresh` and an hourly cron job
  (minute 55, outside the nightly backup windows)
- The script updates the packages `tailscale` and `tailscale-initramfs` and
  rebuilds the initramfs only if a version or the config changed, then checks
  that `tailscaled` is really in the newest image

The role does **not** set up Tailscale in the initramfs. Install and configure
`tailscale-initramfs` on the host first.

## Requirements

- Debian-based host with `initramfs-tools`
- 1Password item `Tailscale Token - Initramfs` in the vault `CI`, field
  `Anmeldedaten`: an ephemeral, reusable Tailscale auth key (`tskey-…`)

## Variables

This role has no variables.

## Usage

The role only has the task file `update.yml`. `playbooks/system/update-inventory.yaml`
runs it for all hosts:

```yaml
- name: Update Tailscale initramfs
  ansible.builtin.include_role:
    name: tailscale-initramfs
    tasks_from: update
```

## Troubleshooting

- Log: `journalctl -t tailscale-initramfs-refresh`
- Force a rebuild: delete `/var/lib/tailscale-initramfs-refresh/stamp` and run
  `tailscale-initramfs-refresh` as root
- After a failed build, fix the cause **before** the next reboot. The script
  tries again every hour.

## Dependencies

This role has no external dependencies.
