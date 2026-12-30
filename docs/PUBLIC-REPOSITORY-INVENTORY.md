# Public Repository Inventory

- **Owner:** `shepdogg6t7-glitch`
- **Reviewed:** 2026-12-30
- **Scope:** Public repositories returned by GitHub repository search for this account.

This is a repository-level index, not a copy of the projects' contents. Descriptions use GitHub metadata where available; otherwise they are brief summaries inferred from the repository name and visible project context.

| Repository | Description | Status |
|---|---|---|
| [wazuh-home-lab](https://github.com/shepdogg6t7-glitch/wazuh-home-lab) | Local Wazuh SIEM lab with Ubuntu endpoint monitoring, SSH detections, hardening, and backups. | Active |
| [proxmox-homelab](https://github.com/shepdogg6t7-glitch/proxmox-homelab) | Proxmox home-lab documentation, network layout, VM snapshots, and troubleshooting. | Active |
| [lone-star-clinic-hipaa-grc](https://github.com/shepdogg6t7-glitch/lone-star-clinic-hipaa-grc) | Clinic HIPAA and GRC project. | Active |
| [shepdogg6t7-glitch](https://github.com/shepdogg6t7-glitch/shepdogg6t7-glitch) | GitHub profile repository. | Active |
| [lone-star-logistics-grc-portfolio](https://github.com/shepdogg6t7-glitch/lone-star-logistics-grc-portfolio) | Logistics GRC portfolio project. | Active |
| [portfolio-hub](https://github.com/shepdogg6t7-glitch/portfolio-hub) | Portfolio landing page and project index. | Active |
| [atlasops](https://github.com/shepdogg6t7-glitch/atlasops) | Open-source, self-hostable AI document intelligence platform. | Active |
| [atlasops-fullstack](https://github.com/shepdogg6t7-glitch/atlasops-fullstack) | ServiceNow ITSM and CMDB sandbox connected to GRC labs. | Active |
| [enterprise-cybersecurity-grc-assessment](https://github.com/shepdogg6t7-glitch/enterprise-cybersecurity-grc-assessment) | Enterprise cybersecurity GRC assessment and automated validation. | Archived |
| [azure-cost-watchdog](https://github.com/shepdogg6t7-glitch/azure-cost-watchdog) | Offline Azure cost audit tool for idle and orphaned resources. | Active |
| [costwatchdog-python](https://github.com/shepdogg6t7-glitch/costwatchdog-python) | Python CostWatchdog project. | Archived |
| [aks-platform](https://github.com/shepdogg6t7-glitch/aks-platform) | AKS platform infrastructure project. | Active |
| [costwatchdog](https://github.com/shepdogg6t7-glitch/costwatchdog) | CostWatchdog infrastructure/configuration project. | Archived |
| [costwatchdog-core](https://github.com/shepdogg6t7-glitch/costwatchdog-core) | Core Python components for CostWatchdog. | Archived |
| [AzureCloudCostWatchdog](https://github.com/shepdogg6t7-glitch/AzureCloudCostWatchdog) | Azure Function to shut down selected non-production VMs. | Archived |
| [shep_linux-netsec-grc-labs](https://github.com/shepdogg6t7-glitch/shep_linux-netsec-grc-labs) | Linux networking, security, and GRC lab work. | Active |
| [my-ai-team](https://github.com/shepdogg6t7-glitch/my-ai-team) | AI team project and related configuration. | Active |
| [Lone-Star-Logistics-Network-Upgrade-Cisco-Packet-Tracer](https://github.com/shepdogg6t7-glitch/Lone-Star-Logistics-Network-Upgrade-Cisco-Packet-Tracer) | Cisco Packet Tracer network-upgrade project. | Active |
| [uptime-kuma-homelab](https://github.com/shepdogg6t7-glitch/uptime-kuma-homelab) | Uptime Kuma home-lab monitoring setup. | Active |
| [vaultwarden-homelab](https://github.com/shepdogg6t7-glitch/vaultwarden-homelab) | Vaultwarden home-lab setup. | Active |
| [docker-portainer-homelab](https://github.com/shepdogg6t7-glitch/docker-portainer-homelab) | Docker and Portainer home-lab setup. | Active |
| [nginx-proxy-manager-homelab](https://github.com/shepdogg6t7-glitch/nginx-proxy-manager-homelab) | Nginx Proxy Manager home-lab setup. | Active |
| [k_r_shepherd_linux-networking-fundamentals](https://github.com/shepdogg6t7-glitch/k_r_shepherd_linux-networking-fundamentals) | Linux networking fundamentals study project. | Archived |
| [docker-desktop-k8s-setup-log](https://github.com/shepdogg6t7-glitch/docker-desktop-k8s-setup-log) | Docker Desktop Kubernetes setup notes. | Active |
| [N10-009-Domain2-Study](https://github.com/shepdogg6t7-glitch/N10-009-Domain2-Study) | CompTIA Network+ N10-009 Domain 2 study guide. | Active |

## Secret scan feedback

- Reviewed current default-branch text files from the 25 public repositories with heuristic checks for credential assignments, common token formats, private-key markers, and command-line passwords.
- No confirmed embedded credentials were identified in the other repositories. Two code-pattern candidates in `atlasops` and `atlasops-fullstack` were environment-based secret handling and bearer-token parsing, not embedded secret values.
- The Wazuh lab working copy now uses placeholders for local addresses, hostnames, and test-password values.
- This is a current-file heuristic scan, not a full Git-history, all-branches, binary-file, or provider-native secret scan. Treat it as a useful check, not a guarantee.
- Never add actual passwords, tokens, private keys, or recovery codes to this inventory.
