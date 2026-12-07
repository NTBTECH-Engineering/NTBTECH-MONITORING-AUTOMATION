# NTBTECH | Infrastructure Monitoring & Observability

Ansible-driven examples of infrastructure metrics, centralized logging and alerting for a mixed Linux, Windows and Proxmox environment.

## Engineering examples

| Area | Demonstrated capabilities |
|---|---|
| Docker deployment | Package repository configuration, service setup and deployment prerequisites. |
| Prometheus and Grafana | Containerized metrics stack, persistent storage, health probes and datasource configuration. |
| Proxmox metrics | Node Exporter setup, scrape configuration, target verification and configuration validation. |
| Windows metrics | Windows Exporter connectivity remediation, firewall scoping and target discovery. |
| Loki and Alloy | Centralized journal and syslog ingestion, configuration validation and recovery paths. |
| Alertmanager | Infrastructure alerting rules, local service deployment and readiness checks. |

## Illustrative architecture

```mermaid
flowchart TD
  P[Example Proxmox nodes] --> M[Prometheus]
  W[Example Windows systems] --> M
  P --> A[Alloy]
  A --> L[Loki]
  M --> G[Grafana]
  L --> G
  M --> R[Alertmanager]
```

The playbooks under `playbooks/` retain the original orchestration logic, including validation, handlers, and rollback where implemented. An existing Proxmox exporter is assumed by the scrape configuration; this repository does not contain its authenticated deployment. Windows Exporter remediation assumes the exporter is installed. External notification credentials, production inventories, and live dashboard data are not supplied. Docker, Ansible collections, operating-system access, and environment-specific configuration must be prepared first. The original examples use some unauthenticated services on restricted interfaces; do not expose them publicly. Configure authentication and network controls for any real deployment.

## Public portfolio safety and validation

This is a sanitized engineering example, not the original private infrastructure configuration. Example addresses use the documentation-only `192.0.2.0/24` network; `example.com` is a reserved example domain. Loopback and wildcard binding addresses are standard protocol values, not private network identifiers. Some conventional service labels and NTBTECH branding are intentionally retained.

Private credentials, certificates, configuration exports and state are not included. Do not use the illustrative network or identifiers for a real deployment. Replace placeholders only in a separate private working copy. Use an explicit inventory and `--limit` for playbooks targeting `all`; review before running any task that changes systems. Never commit execution logs or secrets. These examples were statically reviewed and YAML-parsed after redaction; they were not deployed or integration-tested in the sanitized environment.
