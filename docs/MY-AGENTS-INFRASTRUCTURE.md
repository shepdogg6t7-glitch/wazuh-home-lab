# Home-Lab Infrastructure: My Agents

- **Last updated:** 2026-12-30
- **Scope:** Physical systems and Proxmox VM roles
- **Privacy:** Hostnames and RFC1918 addresses use placeholders in this shareable copy.

## At a glance

| System | Hardware | Operating system | Address | Primary role |
|---|---|---|---|---|
| Yoga 9 | Lenovo Yoga 9 2-in-1 14IMH9; Core Ultra 7 155H; 16 GB RAM; 1 TB NVMe | Windows 11 Pro (build 26300) | Not checked | Daily laptop and administration |
| Agent G-575 | Lenovo G575; AMD E-350, 2 cores / 2 threads; 16 GB DDR3L | Ubuntu 22.04.5 LTS | `[WAZUH-IP]` | Wazuh monitoring and recording |
| `[PROXMOX-HOST]` | Alienware M17x R3; Core i7-2670QM, 4 cores / 8 threads; 8 GB RAM | Proxmox VE | `[PROXMOX-IP]` | Hosts practice machines |
| VM 100 | Ubuntu Server; 4 GB RAM; 32 GB disk | Ubuntu Server | `[VM IP not recorded]` | Practice VM; starts on Proxmox boot |

## Yoga 9 — daily laptop

| Field | Value |
|---|---|
| Model | Lenovo Yoga 9 2-in-1 14IMH9 |
| CPU | Intel Core Ultra 7 155H |
| Cores / threads | 16 / 22 |
| RAM | 16 GB LPDDR5, soldered |
| Graphics / NPU | Intel Arc graphics; Intel AI Boost |
| Storage | 1 TB Samsung NVMe SSD |
| OS | Windows 11 Pro (build 26300) |
| Hostname / IP | Not checked |
| Role | Daily laptop and lab administration |

## Agent G-575 — Wazuh server

| Field | Value |
|---|---|
| Model | Lenovo G575 |
| Hostname | `[WAZUH-HOST]` |
| CPU | AMD E-350, 1.6 GHz |
| Cores / threads | 2 / 2 |
| RAM | 16 GB DDR3L installed; approximately 15 GB usable |
| Memory snapshot | Approximately 10 GB available; no swap in use |
| Storage | Samsung 870 EVO 1 TB SSD |
| Optical drive | HL-DT-ST DVD writer (GT33N) |
| OS | Ubuntu 22.04.5 LTS |
| IP | `[WAZUH-IP]` |
| Role | Wazuh monitoring and recording |

## Proxmox host

| Field | Value |
|---|---|
| Model | Alienware M17x R3 laptop |
| Hostname | `[PROXMOX-HOST]` |
| CPU | Intel Core i7-2670QM, 2.2 GHz |
| Cores / threads | 4 / 8 |
| RAM | 8 GB |
| Storage | 94 GB system volume; 293 GB `socstorage` volume |
| Software | Proxmox VE |
| IP | `[PROXMOX-IP]` |
| Role | Hypervisor for lab/practice machines |

### VM 100

| Field | Value |
|---|---|
| Guest OS | Ubuntu Server |
| Memory | 4 GB |
| Disk | 32 GB |
| Start behavior | Starts on host boot |
| IP | Not recorded |

## How the systems fit together

- **G-575** watches and records security activity with Wazuh.
- **The Proxmox host** provides the environment where practice machines run.
- **VM 100** is an Ubuntu Server guest on the Proxmox host.
- **Yoga 9** is the daily-use/admin workstation.

## Optional: monitor the Proxmox host

Installing a Wazuh agent directly on Proxmox is optional. A host agent can report Proxmox host logins and changes that an agent inside VM 100 cannot see. If adding it, verify compatibility with the deployed Wazuh Manager and use the stated matching agent version **4.7.5** only if that is still the version deployed; the current master lab document lists a separate Wazuh 4.9.0 setup, so confirm the actual Manager version before installation.

## Data notes and exclusions

- The G-575 memory figures are consistent as installed versus usable capacity: 16 GB installed and about 15 GB usable.
- The G-575 memory availability is a point-in-time observation, not a reserved allocation.
- Ubuntu loop devices are mostly Snap mount entries and are not separate physical disks.
- `172.x` addresses belong to Docker internal networks; they are not recorded as host LAN addresses here.
- The two DisplayLink entries on the Yoga 9 are USB display adapters, such as a dock, not additional graphics cards.
- Yoga 9 graphics/NPU and G-575 optical drive are recorded from the supplied hardware notes; verify with the system if exact device IDs are needed.
- The VM 100 IP, Yoga 9 hostname/IP, and G-575 graphics details have not been checked.

## Quick inventory CSV

The sortable spreadsheet-compatible inventory is in [`HOME-LAB-INVENTORY.csv`](./HOME-LAB-INVENTORY.csv).
