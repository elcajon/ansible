# Ansible Infrastructure Scripts

Ansible Playbooks und Roles zur Automatisierung von Server-Setup und -Konfiguration.

## Voraussetzungen

- ansible-core 2.21 oder 2.22 (beide laufen in der CI)
- Python-Pakete `proxmoxer` und `requests` (Proxmox) bzw. `python-dateutil` und `requests` (Hetzner) in der Python-Umgebung von Ansible
- Tailscale auf dem eigenen Rechner verbunden: Komodo- und Pangolin-API sind nur im Tailnet erreichbar
- [1Password CLI](https://developer.1password.com/docs/cli/) (`op`) konfiguriert
- SSH-Zugang zu den Zielsystemen

## Setup

```bash
ansible-galaxy collection install -r requirements.yaml
```

Die Versionen sind fest eingetragen. Nach einem Renovate-Update den Befehl erneut ausführen.

1Password über den Service-Account-Token (nur Vault **CI**) statt über die persönliche Freigabe:

```bash
T="$(security find-generic-password -a "$USER" -s claude-op-ci -w)" && [ -n "$T" ] \
  && OP_SERVICE_ACCOUNT_TOKEN="$T" ansible-playbook playbooks/...
```

## Playbooks

```bash
# Hetzner Cloud Server erstellen
ansible-playbook playbooks/infrastructure/create-hetzner.yaml

# Proxmox LXC Container erstellen
ansible-playbook playbooks/infrastructure/create-debian-lxc-pve.yaml

# Bestehendes Debian/Ubuntu System konfigurieren
ansible-playbook playbooks/system/setup-generic-debian-by-ip.yaml

# Inventar über Tailscale aktualisieren
ansible-playbook playbooks/system/update-inventory.yaml
```

### Neuen Server aufsetzen

- Name und IP müssen unbenutzt sein. Existiert der Name schon im Tailnet, richtet das Playbook den vorhandenen Server erneut ein, statt einen neuen anzulegen.
- SSH wird erst im letzten Schritt abgeschaltet und nur, wenn Tailscale SSH aktiv ist.
- Hetzner: Ohne `-e '{"server_firewalls": ["<name>"]}'` bekommt der Server keine Cloud-Firewall.
- Rclone: Die Konfiguration mit allen Cloud-Zugängen landet auf jedem Server. Für Testserver weglassen mit `-e rclone_config=`.
- Restore-Test: Nur den Ordner des Stacks nach `/srv` zurückspielen. `/srv/komodo-periphery`, `/etc/newt` und `/var/lib/tailscale` gehören zur Identität des Originalservers und dürfen nicht auf einem zweiten Server laufen.

## Roles

| Role | Beschreibung |
|------|-------------|
| `base-system` | Grundlegende Systemkonfiguration |
| `security` | SSH-Hardening, automatische Updates, IP-Forwarding, needrestart (keine Host-Firewall) |
| `shell-config` | ZSH mit Oh-My-Zsh |
| `container-tools` | Docker, ctop, `ip_nonlocal_bind` |
| `komodo-periphery` | Komodo-Periphery-Agent als systemd-Dienst |
| `backup-tools` | RCLONE für Cloud-Storage |
| `monitoring-tools` | System-Monitoring |
| `pangolin-newt` | Pangolin Newt Reverse-Proxy |
| `tailscale-initramfs` | Hält Tailscale im Initramfs (LUKS-Entsperren) aktuell; nur Hosts mit `/etc/tailscale/initramfs/config` |
| `proxmox-setup` | Proxmox-Host Konfiguration |

## Inventar

Dynamisches Inventar via Tailscale (`inventories/tailscale.py`).

## 1Password

Alle Secrets werden über `community.general.onepassword` aus dem Tresor **CI** geladen. Folgende Einträge müssen vorhanden sein:

| Eintrag | Felder |
|---------|--------|
| `Hetzner Cloud API` | `token` |
| `Proxmox API` | `Host-Name`, `Benutzername`, `TokenID`, `Anmeldedaten`, `Pool` |
| `Tailscale Token` | `Anmeldedaten` |
| `Tailscale Token - Initramfs` | `Anmeldedaten` (ephemerer Auth-Key für das Initramfs) |
| `Komodo` | `Key`, `Secret` |
| `Pangolin - Weinheim` | `Anmeldedaten`, `Host-Name`, `Organisation` |
| `MBA SSH - Public Key` | `Benutzername` |
| `Rclone Config` | *(Dokument, geladen via `onepassword_doc`)* |

## Lizenz

MIT
