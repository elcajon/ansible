# Komodo Periphery Role

Installs and configures the [Komodo](https://komo.do) Periphery agent **directly
as a systemd service** (instead of in a container), analogous to the
`pangolin-newt` role. Targets Komodo v2 (PKI onboarding).

## How it works

- On **first install** (`tasks/komodo_api.yml`), an onboarding key is requested
  from Komodo Core via the admin API (`POST /write/CreateOnboardingKey`) and
  written into `periphery.config.toml`. On first connect Periphery generates its
  own Ed25519 keypair (`{{ periphery_root_directory }}/keys/periphery.key`) and
  sends only its public key to Core. The onboarding key is then removed from the
  config (no long-lived secret is stored).
- The binary is kept current by a daily updater (`/etc/cron.daily/periphery_update`)
  tracking the latest `moghtech/komodo` release (asset `periphery-{x86_64,aarch64}`).
  No version pinning.
- Periphery runs in **outbound mode**: it dials `core_address`; Core does not need
  to reach the agent's inbound port.

## Setup vs. update

- **Setup** (`apply-server-roles.yaml`): installed on every host where Docker is
  installed (`install_periphery: "{{ docker | bool }}"`).
- **Update** (`update-inventory.yaml` → `tasks/update.yml`): if Docker is present,
  Periphery is updated to the latest version — or installed, for hosts that have
  Docker but not yet Periphery (transition cases). Hosts that already have a key
  need no Komodo API access; only the setup checks their registration.

## Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `install_periphery` | `false` | Install/configure Periphery on this host. |
| `komodo_core_host` | `pangolin` | Tailscale name of the host that runs Komodo Core. |
| `komodo_core_address` | `http://<Tailscale IP of komodo_core_host>:8080` | Address Periphery dials (outbound mode). The control node looks up the IP with `tailscale ip -4` (CLI path: `tailscale_local_command` in `inventories/group_vars/all.yml`), so it must be in the tailnet. The hosts get the **IP**: it needs no DNS and avoids the `/etc/hosts` short-name trap on the Core host itself (where the short name resolves to `127.0.1.1`). If Core gets a new IP, the next run writes it. |
| `komodo_api_url` | `{{ komodo_core_address }}` | Komodo Core API endpoint for `CreateOnboardingKey`. Must be the **internal** Core address — the public UI URL (`op://CI/Komodo/URL`, `https://komodo.max-venz.io`) sits behind the Pangolin auth proxy and rejects API calls with HTTP 302. |
| `komodo_api_key` / `komodo_api_secret` | `""` | Admin API credentials. Inject from `op://CI/Komodo/{Key,Secret}`. |
| `periphery_connect_as` | `""` (auto) | Server name registered in Komodo. Empty = the host's **Tailscale HostName** (fallback: `ansible_facts.hostname`), so setup and update playbooks write the same name. |
| `periphery_root_directory` | `/srv/komodo-periphery` | Root dir (mirrors compose `PERIPHERY_ROOT_DIRECTORY`). |
| `periphery_stack_dir` | `/srv` | Stack dir (mirrors compose `PERIPHERY_STACK_DIR`). |
| `periphery_include_disk_mounts` | `[/etc/hostname]` | Disk-report whitelist (mirrors compose). |
| `periphery_onboarding_key_ttl` | `3600` | Lifetime of the onboarding key in seconds. |
| `periphery_check_registration` | `true` | Ask Core whether a host with an existing key is registered. `tasks/update.yml` turns this off. |
| `periphery_verify_retries` | `12` | How often `tasks/verify.yml` checks (every 5 s) whether Komodo sees the server. |
| `periphery_disable_terminals` | `false` | Disable remote shell access. |

## Notes

- The host needs the Tailscale tag `tag:komodo-client` to reach Core. It is
  assigned by hand in the Tailscale console; the setup prints a reminder.
- Periphery creates its own key on startup, even if it never reached Core. The
  role therefore asks Core whether it knows the server and requests a new
  onboarding key if not. After fixing the tag, just run the playbook
  again, using the host's Tailscale name.
- Both `komodo_core_address` (agent connection) and `komodo_api_url` (admin API
  call) use the **internal** Core address (Core's Tailscale IP, port 8080).
  The public UI URL `https://komodo.max-venz.io` is behind the Pangolin auth proxy
  and cannot be used for API calls (returns HTTP 302 to a login page).
- `connect_as` must match the server name registered in Komodo. Core matches
  the outbound connection by name only and does **not** log an unknown name —
  the server just shows as unhealthy.
- The name is derived the same way in every playbook (Tailscale HostName), never
  from the setup prompt (which is often an IP). If a run changes `connect_as`
  compared to the existing config (e.g. a host onboarded under its IP, or a
  renamed host), the role reports a changed task
  **"ACHTUNG: Server in Komodo umbenennen"** with the old and new name. Rename
  the server in Komodo accordingly; the registered public key stays valid, no
  new onboarding is needed. To keep a different name, set
  `periphery_connect_as` for that host.
