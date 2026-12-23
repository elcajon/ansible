# Backup Tools Role

This role installs and configures RCLONE for cloud storage integration on a
Debian-based server. Both parts are off by default, because the configuration
contains all cloud credentials. Only `pangolin` gets the configuration
(`inventories/host_vars/pangolin.yml`): the zerobyte container mounts it and
ships its own rclone binary.

## Variables

| Variable | Default Value | Description |
|----------|---------------|-------------|
| backup_tools_install_rclone | False | Install the rclone binary on the host |
| backup_tools_deploy_rclone_config | False | Write `/root/.config/rclone/rclone.conf` (mode 0600) |
| rclone_config | "" | RCLONE configuration as string (written directly to configuration file) |

## Example

```yaml
- hosts: all
  roles:
    - role: backup-tools
      backup_tools_deploy_rclone_config: true
      rclone_config: |
        [remote]
        type = s3
        provider = AWS
        access_key_id = your-access-key
        secret_access_key = your-secret-key
        region = eu-central-1
```

## Dependencies

This role has no external dependencies but requires internet access to download RCLONE.

## Notes

- The role never removes an existing binary or configuration.
- `update-inventory` still updates rclone on hosts where it is already installed.
