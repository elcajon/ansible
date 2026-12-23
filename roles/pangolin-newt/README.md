# Pangolin Newt Role

This role installs and configures Newt on a Debian-based server.

## Features

- Installation and configuration of the Newt tool via an update/installation script
- Setup of the Newt service for automatic execution
- Provision of a daily update script for Newt
- Reuse of `/etc/newt/newt.env`, including a configuration restored from backup,
  without requesting new credentials or creating a Pangolin site
- Migration of credentials from a legacy `newt.service` command line
- An incomplete existing configuration fails instead of creating a new identity

## Pangolin API access

The API calls run on the control node (`delegate_to: localhost`), not on the
target. The control node must be in the tailnet, because the integration API is
meant to be reachable over Tailscale only. Newt itself connects to the public
Pangolin endpoint returned by the API.

## Backup and restore

Include `/etc/newt/newt.env` in the encrypted backup alongside `/srv`.
Restore it with root ownership and mode `0600` **before** running the setup role.
Only a host without an existing configuration or legacy service creates a new
Pangolin site. Existing installations do not need Pangolin API credentials for
this role. The installer still maintains the binary, service unit and update job.

For host Tailscale, include `/var/lib/tailscale` in the backup. Restore that
directory before running any server setup playbook. The shared Tailscale setup
starts the daemon without `tailscale up` or a new auth key when a nonempty
`tailscaled.state` exists, preserving device identity and preferences. A deleted,
expired or revoked device may still require deliberate reauthentication; setup
does not silently replace it. Do not run the original and restored host with the
same identity simultaneously. Initramfs Tailscale remains a separate boot identity.

## Variables

| Variable | Default Value | Description |
|----------|---------------|-------------|
| install_newt | False | Enables the installation and configuration of Newt |
| site_name | "Remote Server" | Name of the Pangolin site to create |
| pangolin_api_endpoint | "https://api.example.com/v1" | Base URL of the integration API |
| pangolin_api_token | "" | API token |
| pangolin_organization_id | "org-1" | Pangolin organization |

The setup playbooks set these from the 1Password item `Pangolin - Weinheim`.

## Dependencies

This role has no external dependencies but requires internet access to download Newt.

## Notes

- Newt is only installed and configured when the `install_newt` variable is set to `True`.
- The role sets up both an update script and a systemd service for Newt.
- The update script is set up as a daily cron job to keep Newt current.
