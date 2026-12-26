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

`update-inventory.yaml` braucht 1Password nur für Hosts mit Tailscale im Initramfs und für Docker-Hosts ohne Komodo Periphery. Fehlt der Zugang dann, bricht es ab, bevor es etwas ändert.

### Neuen Server aufsetzen

- Name und IP müssen unbenutzt sein. Existiert der Name schon im Tailnet, richtet das Playbook den vorhandenen Server erneut ein, statt einen neuen anzulegen.
- Tailscale-Tags werden von Hand in der Konsole vergeben: `tag:komodo-client` für Docker-Hosts (sonst sieht Komodo den Server nicht) und `tag:ansible` für `update-inventory.yaml`. Das geht, sobald der Host im Tailnet erscheint; das Playbook weist darauf hin. Kam der Tag zu spät, das Playbook mit dem Tailscale-Namen des Hosts erneut starten. Es holt die Komodo-Anmeldung nach.
- SSH wird erst im letzten Schritt abgeschaltet und nur, wenn Tailscale SSH aktiv ist.
- Hetzner: Neue Server bekommen die Cloud-Firewall `ansible-standard` (von außen nur ICMP und Tailscale). Port 22 ist nur während der Einrichtung offen. Soll ein Server direkt aus dem Internet erreichbar sein, eine passende Firewall mitgeben: `-e '{"server_firewalls": ["<name>"]}'`.
- Restore-Test: Nur den Ordner des Stacks nach `/srv` zurückspielen. `/srv/komodo-periphery`, `/etc/newt` und `/var/lib/tailscale` gehören zur Identität des Originalservers und dürfen nicht auf einem zweiten Server laufen.

## Roles

| Role | Beschreibung |
|------|-------------|
| `base-system` | Grundlegende Systemkonfiguration |
| `security` | SSH-Hardening, automatische Updates, IP-Forwarding, needrestart (keine Host-Firewall) |
| `shell-config` | ZSH mit Oh-My-Zsh |
| `container-tools` | Docker, `ip_nonlocal_bind` |
| `komodo-periphery` | Komodo-Periphery-Agent als systemd-Dienst |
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

## Lizenz

[MIT](LICENSE)
