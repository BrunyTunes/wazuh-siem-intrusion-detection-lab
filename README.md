# Enterprise SIEM Detection & Incident Triage Lab (Wazuh)

![Wazuh](https://shields.io)
![MITRE ATT&CK](https://shields.io)
![Platform](https://shields.io)

## Executive Summary

Designed and deployed a three-node virtualized Security Operations Center (SOC) lab using **Wazuh SIEM (v4.14.11)**, **Kali Linux**, and **Metasploitable 3** to simulate, detect, and investigate a multi-stage intrusion capturing 1,073 correlated events (including 855 authentication failures and 2 successes), tuning real-time `inotify` File Integrity Monitoring (FIM) on `/etc/cron.d`, and documenting forensic extraction and hardening controls.

---

## Lab Architecture & Topology

The environment runs on an isolated VirtualBox NAT Network (`10.0.2.0/24`) featuring the Wazuh SIEM manager (`10.0.2.3`), a monitored Metasploitable3 endpoint (`10.0.2.15` running Wazuh Agent ID `001`), and a Kali Linux adversary host (`10.0.2.4`).

![Endpoint Enrollment](01-endpoint-enrollment.png)

---

## Attack Simulation & MITRE ATT&CK Mapping

The adversary simulation progressed through reconnaissance (Nmap service discovery **T1046**), credential access (Hydra SSH brute-force **T1110.001**), initial access (valid SSH **T1021.004 / T1078**), and persistence via a root reverse-shell cron job (**T1053.003**).

---

## Detection Telemetry & Forensic Analysis

* **Summary Metrics:** 1,073 total SIEM events, 855 brute-force failures, 2 successes, and triggers across GDPR, GPG13, and HIPAA frameworks.
* **Forensic Evidence:** Confirmed PAM authentication bursts in `/var/log/auth.log` targeting `root` from `10.0.2.4`.
* **FIM & Runbook:** Real-time `inotify` monitoring on `/etc/cron.d` immediately flagged cron additions, modifications, and deletions.

![Threat Hunting Dashboard](02-threat-hunting-dashboard.png)
![Forensic Document Details](03-forensic-document-details.png)
![FIM Cron Persistence](04-fim-cron-persistence.png)

### Reproducibility & Remediation
Deploy the Wazuh agent on the target (`10.0.2.5`), enable real-time FIM for `/etc/cron.d` in `/var/ossec/etc/ossec.conf`, execute the simulation from Kali, and harden the environment by disabling root/password SSH authentication, enabling Wazuh Active Response (`firewall-drop`), and restricting cron permissions to `0600`.
