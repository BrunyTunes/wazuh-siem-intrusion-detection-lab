# Enterprise SIEM Detection & Incident Triage Lab (Wazuh)

## Executive Summary
Deployed a three-node SOC lab using **Wazuh SIEM (v4.14.11)**, **Kali Linux**, and **Metasploitable 3** to simulate and analyze a multi-stage intrusion, featuring real-time file integrity monitoring (FIM) on `/etc/cron.d` and forensic log extraction.

## Lab Architecture & Topology
Isolated VirtualBox NAT Network (`10.0.2.0/24`) connecting the Wazuh SIEM manager/indexer, the monitored Ubuntu endpoint (`10.0.2.15`), and the Kali Linux adversary host.

![Endpoint Enrollment](01-endpoint-enrollment.png)

## Attack Simulation & MITRE ATT&CK Mapping
Simulated reconnaissance, SSH brute-forcing via Hydra, initial access, and cron-based persistence, mapped directly to MITRE ATT&CK techniques.

## Detection Telemetry & Forensic Analysis
Captured authentication failure bursts, Wazuh detection rules, and real-time kernel `inotify` FIM alerts.

![Threat Hunting Dashboard](02-threat-hunting-dashboard.png)
![Forensic Document Details](03-forensic-document-details.png)
![FIM Cron Persistence](04-fim-cron-persistence.png)

## Reproducibility Runbook
Provides step-by-step bash commands for agent deployment on `10.0.2.15`, real-time FIM configuration on `/etc/cron.d`, adversary simulation on `10.0.2.4`, and cron persistence testing.

## Containment & Remediation Recommendations
Recommended hardening steps include disabling SSH password authentication, enabling Wazuh Active Response, and restricting cron directory permissions.

