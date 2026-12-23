# Container Tools Role

This role installs and configures container tools on a Debian-based server.

## Features

- Installation of Docker from the official apt repository (`download.docker.com`).
  Hosts that already have Docker are left unchanged.
- `/etc/docker/daemon.json` for new installations: rotated logs (`local` driver)
  and `live-restore`. An existing file is never overwritten.
- `net.ipv4.ip_nonlocal_bind = 1` (`/etc/sysctl.d/99-nonlocal-bind.conf`), so
  containers can bind to the Tailscale IP before `tailscale0` is up after a
  reboot. `update-inventory` also applies this to existing Docker hosts.
- Installation of [ctop](https://github.com/bcicen/ctop) to `/usr/local/bin/ctop`

## Variables

| Variable | Default Value | Description |
|----------|---------------|-------------|
| install_docker | False | Enables the installation of Docker and ctop |
| container_tools_docker_daemon_config | see [defaults/main.yml](defaults/main.yml) | Content of `daemon.json` for new installations |

## Example

```yaml
- hosts: all
  roles:
    - role: container-tools
      install_docker: True
```
