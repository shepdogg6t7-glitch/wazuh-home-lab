# Home-Lab Documentation

- **Owner:** `[Name]`
- **Purpose:** `[Primary lab goal]`
- **Environment:** Local, isolated/lab network
- **Last reviewed:** 2026-12-30
- **Next review:** `[Date]`

> Replace every bracketed placeholder. Remove credentials, private hostnames, LAN addresses, API keys, and recovery codes before sharing the document.

## 1. Lab Summary

| Item | Current value |
|---|---|
| Lab name | `[Lab name]` |
| Primary platform | Windows 11, WSL 2, Ubuntu 22.04 |
| Container runtime | Docker Desktop 29.8.0 |
| Main workload | Wazuh 4.9.0 single-node SIEM |
| Network scope | Local LAN only |
| Backup target | `[External drive / mount path]` |
| Recovery objective | `[e.g., restore within 2 hours]` |
| Data classification | Lab only / not production |

System-by-system hardware details and current roles are recorded in [`MY-AGENTS-INFRASTRUCTURE.md`](./MY-AGENTS-INFRASTRUCTURE.md).

## 2. Goals and Scope

- Build and operate a functioning local SOC.
- Deploy and monitor Wazuh Manager, Indexer, and Dashboard components.
- Onboard one or more endpoints.
- Create, test, and triage custom detection rules.
- Maintain credentials, backups, and recovery procedures.
- Practice incident investigation without exposing the lab to the internet.

**Out of scope:** `[List items]`

**Known limitations:**

- Single-node Wazuh deployment; no HA or clustering.
- No internet-facing Wazuh services.
- Documentation may contain generic TEST-NET-2 addresses for public copies.
- The lab is not a production security system.

## 3. Architecture

Current physical roles from the supplied hardware inventory: the Lenovo G575 (`[WAZUH-HOST]`, `[WAZUH-IP]`) is the Wazuh monitoring system; the Alienware M17x R3 (`[PROXMOX-HOST]`, `[PROXMOX-IP]`) is the Proxmox host for practice VMs; and the Lenovo Yoga 9 is the daily/admin laptop. VM 100 is an Ubuntu Server guest on Proxmox. Confirm the Wazuh Manager version before installing additional agents, because the supplied 4.7.5 suggestion differs from the 4.9.0 setup documented below.

**Deployment note:** The existing deployment and backup runbooks below describe Wazuh in Docker Desktop/WSL 2, while the supplied current hardware notes identify the G-575 as the Wazuh server. Confirm whether the Docker/WSL deployment is historical or still active before using those runbooks; do not assume the G-575 is running the documented 4.9.0 stack.

```text
Yoga 9 (daily/admin)
    |
    +-- G-575 / [WAZUH-HOST] (Wazuh monitoring)
    |
    +-- [PROXMOX-HOST] / Proxmox VE
          |
          +-- VM 100 / Ubuntu Server (practice machine)
```

| Component | Host/VM | Address | Role | Status |
|---|---|---|---|---|
| Windows 11 host | Physical | `[LAN IP]` | Docker/WSL host | `[Active]` |
| Wazuh Manager | WSL 2/Docker | `[Manager IP]` | Event intake and analysis | `[Active]` |
| Wazuh Indexer | WSL 2/Docker | Internal container network | Search and event storage | `[Active]` |
| Wazuh Dashboard | WSL 2/Docker | `[Dashboard URL]` | User interface | `[Active]` |
| Ubuntu endpoint | `[Endpoint type]` | `[Endpoint IP]` | Wazuh agent host | `[Active]` |
| Lenovo G575 (`[WAZUH-HOST]`) | Physical | `[WAZUH-IP]` | Wazuh monitoring and recording | `[Verify]` |
| Alienware M17x R3 (`[PROXMOX-HOST]`) | Physical / Proxmox VE | `[PROXMOX-IP]` | Hypervisor for practice VMs | `[Verify]` |
| VM 100 | Proxmox guest | `[Not recorded]` | Ubuntu Server practice machine | `[Verify]` |

## 4. Hardware and Resource Allocation

| Resource | Windows host | WSL 2 | Notes |
|---|---:|---:|---|
| CPU | `[Cores/threads]` | `[Limit]` | Docker workloads |
| RAM | 16 GB | 12 GB | 4 GB swap configured |
| Storage | `[Size]` | `[Size]` | External backup drive separate |
| GPU | `[Model]` | N/A | `[Notes]` |
| Network | `[Adapter]` | `[Mode]` | `[Notes]` |

WSL kernel setting:

```bash
sysctl vm.max_map_count
# Required value: 262144
```

## 5. Software Inventory

| Software | Version | Location | Configuration |
|---|---|---|---|
| Windows | 11 | Windows host | `.wslconfig` |
| Ubuntu | 22.04 | WSL 2 | `/etc/wsl.conf` and `/etc/sysctl.conf` |
| Docker Desktop | 29.8.0 | Windows host | WSL integration enabled |
| Docker Compose | v5.5.1 | Ubuntu | Docker Compose plugin |
| Wazuh stack | 4.9.0 | Docker | `~/wazuh-docker/single-node` |
| Wazuh agent | 4.9.0-1 | Ubuntu endpoint | Package held with `apt-mark hold` |

Full inventory fields are maintained in [`HOME-LAB-INVENTORY.csv`](./HOME-LAB-INVENTORY.csv).

## 6. Network and Firewall

| Service | Protocol/Port | Source | Destination | Access |
|---|---|---|---|---|
| Wazuh agent enrollment/events | TCP 1514 | Endpoint | Manager | Lab-only |
| Wazuh Dashboard | HTTPS 443 | Approved lab host | Manager host | Lab-only |
| Wazuh agent enrollment | TCP 1515 | Endpoint | Manager | Lab-only |
| SSH | TCP 22 | Admin workstation | Endpoint | Lab-only |

Record real LAN addresses in a private copy. Use TEST-NET-2 addresses or placeholders in any public copy.

## 7. Credentials and Secrets

Do not store passwords or tokens in this document or in Git.

| Secret | Storage location | Rotation date | Owner | Notes |
|---|---|---|---|---|
| Wazuh `admin` | `[Password manager / secret store]` | `[Date]` | `[Owner]` | Reserved account handled separately |
| Wazuh dashboard user | `[Password manager]` | `[Date]` | `[Owner]` | `[Notes]` |
| Endpoint admin | `[Password manager]` | `[Date]` | `[Owner]` | `[Notes]` |
| SSH key | `[Key location]` | `[Date]` | `[Owner]` | `[Notes]` |

Password rotation record:

1. Confirm an admin account other than `admin` can authorize the change.
2. Update the value in `internal_users.yml`.
3. Stream the config into the container and verify it with `md5sum`.
4. Run `securityadmin.sh`.
5. Confirm `Done with success`.
6. Test a fresh dashboard login.
7. Record the rotation date and invalidate old credentials.

## 8. Deployment Runbook

### Start

```bash
cd ~/wazuh-docker/single-node
docker compose up -d
docker compose ps
```

### Stop

```bash
cd ~/wazuh-docker/single-node
docker compose down
```

### Health checks

```bash
docker compose ps
docker ps
curl -k https://localhost
sysctl vm.max_map_count
```

On the endpoint:

```bash
sudo systemctl status wazuh-agent
sudo tail -n 50 /var/ossec/logs/ossec.log
```

## 9. Agent Onboarding

1. Match the agent version to the deployed Manager version.
2. Import the Wazuh package key and repository.
3. Install the pinned package.
4. Hold the package to prevent unintended upgrades.
5. Enable and start the agent service.
6. Confirm the endpoint appears as Active in the dashboard.
7. Verify the agent connects on TCP 1514.

Example pinned install:

```bash
sudo apt update
sudo WAZUH_MANAGER='[MANAGER-IP]' apt install -y --allow-downgrades wazuh-agent=4.9.0-1
sudo apt-mark hold wazuh-agent
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

Rollback or recovery of agent package state:

```bash
sudo apt-mark unhold wazuh-agent
sudo apt update
```

## 10. Detection Engineering

| Rule ID | Name | Trigger | MITRE technique | Severity | Status |
|---|---|---|---|---|---|
| 100100 | SSH brute-force burst | 5+ invalid users / 60 seconds | T1110.001 | 12 | Tested |
| 100101 | Successful login after brute-force | Successful SSH login after burst | T1078 | 13 | Tested |
| `[ID]` | `[Name]` | `[Logic]` | `[Technique]` | `[Level]` | `[Status]` |

Test and deploy a rule:

```bash
sudo nano /var/ossec/etc/rules/local_rules.xml
sudo md5sum /var/ossec/etc/rules/local_rules.xml
docker exec single-node-wazuh.manager-1 /var/ossec/bin/wazuh-logtest
docker exec single-node-wazuh.manager-1 /var/ossec/bin/wazuh-control restart
```

Validate alert samples, rule level, timestamp, source IP, endpoint, and MITRE mapping. Store sanitized evidence under `screenshots/` and `configs/`.

## 11. Backup and Restore

### Backup

```bash
cd ~/wazuh-docker/single-node
./scripts/backup-wazuh.sh
```

The backup script currently:

1. Archives Compose configuration, configs, and certificates.
2. Stops the stack to quiesce volumes.
3. Archives 14 persistent Docker volumes.
4. Restarts the stack.
5. Deletes snapshots older than 30 days.

It intentionally excludes `wazuh_queue` because it is a transient event queue and may add substantial backup size without restoration value.

### Restore checklist

- [ ] Provision a clean host with matching OS and Docker versions.
- [ ] Restore the Compose/configuration archive.
- [ ] Restore certificates and configuration files.
- [ ] Restore persistent Docker volumes.
- [ ] Validate ownership and permissions.
- [ ] Start the stack.
- [ ] Verify Indexer, Manager, and Dashboard health.
- [ ] Reconnect endpoints.
- [ ] Check alert ingestion and custom rules.
- [ ] Rotate exposed credentials if the backup may be compromised.

## 12. Monitoring and Evidence

| Evidence | Location | Update frequency |
|---|---|---|
| Architecture changes | This document | Per change |
| Deployment logs | `notes/` | Per milestone |
| Alert samples | `configs/` | Per detection test |
| Screenshots | `screenshots/` | Per milestone |
| Backup logs | `[Backup target]` | Each backup |
| Service status | `[Monitoring location]` | `[Frequency]` |

## 13. Change Log

| Date | Change | Reason | Owner | Validation |
|---|---|---|---|---|
| 2026-09-27 | Wazuh 4.9.0 deployed | Lab baseline | `[Owner]` | Docker stack healthy |
| 2026-09-27 | WSL resources and kernel tuning updated | Indexer startup requirements | `[Owner]` | `vm.max_map_count=262144` |
| 2026-09-27 | Backup script implemented | Reproducible recovery | `[Owner]` | 14 volumes, ~30 sec |
| 2026-09-28 | Ubuntu endpoint onboarded | Real endpoint telemetry | `[Owner]` | Agent active |
| `[Date]` | `[Change]` | `[Reason]` | `[Owner]` | `[Validation]` |

## 14. Troubleshooting

| Symptom | Likely cause | Check | Resolution |
|---|---|---|---|
| Docker unavailable in WSL | WSL integration stuck | `docker version` | Restart Docker Desktop and WSL |
| Indexer will not start | `vm.max_map_count` too low | `sysctl vm.max_map_count` | Set to `262144` |
| Agent cannot enroll | Agent newer than Manager | `dpkg -l wazuh-agent` | Pin and downgrade to Manager-compatible version |
| Agent fails with config tag error | Config from newer agent installed | Inspect `<syscollector>` tags | Remove unsupported tags and restart |
| Dashboard login fails | Credentials or security config changed | Security-admin output and browser session | Reapply config, verify success, log in fresh |
| Bind mount shows stale file | WSL bind mount caching | Compare `md5sum` | Stream file into container and verify |
| Backup grows unexpectedly | Transient queue volume included | Check volume sizes | Exclude `wazuh_queue` |

## 15. Annual and Periodic Maintenance

**Weekly**

- Review agent status.
- Review alerts and failed service health.
- Confirm backup creation and expected size.

**Monthly**

- Test backup restore procedure on a disposable host or snapshot.
- Review firewall and credential access.
- Remove stale lab accounts and old evidence.

**Before an upgrade**

- Back up Compose files, configs, certificates, and volumes.
- Verify release compatibility across Manager and agents.
- Test in a disposable environment.
- Update this document and the change log.

## 16. Public Repositories

The account-level index of public repositories and the scope and limits of the secret scan are documented in [`PUBLIC-REPOSITORY-INVENTORY.md`](./PUBLIC-REPOSITORY-INVENTORY.md).
