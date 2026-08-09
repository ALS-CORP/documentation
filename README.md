# ALS-CORP — Enterprise Cybersecurity Laboratory

> A fictional enterprise environment designed and operated as
> a practical cybersecurity engineering laboratory.

---

## Overview

ALS-CORP is a personal cybersecurity engineering laboratory
designed to simulate the architecture, infrastructure,
security operations and attack/defense lifecycle of a
modern enterprise environment.

The project is being built as a long-term practical
portfolio and learning environment.

The laboratory covers:

- Enterprise Networking
- Network Segmentation
- Firewalls
- IDS/IPS
- Windows Server
- Active Directory
- Linux
- SIEM
- Detection Engineering
- Incident Response
- Threat Hunting
- Red Team Operations
- Cloud Security
- DevSecOps
- Infrastructure as Code
- Security Automation

---

## Target Architecture

```text
                         ┌─────────────────────┐
                         │       AWS CLOUD     │
                         │                     │
                         │ IAM / GuardDuty     │
                         │ EC2 / VPC           │
                         │ CloudTrail / S3     │
                         │ CI/CD               │
                         │ Site-to-Site VPN    │
                         └──────────┬──────────┘
                                    │
                              IPsec VPN
                                    │
                         ┌──────────▼──────────┐
                         │      PERIMETER      │
                         │                     │
                         │ pfSense             │
                         │ Suricata IDS/IPS    │
                         └──────────┬──────────┘
                                    │
              ┌─────────────────────┼─────────────────────┐
              │                     │                     │
              ▼                     ▼                     ▼
       VLAN 10                 VLAN 20                VLAN 99
       SERVERS                 WORKSTATIONS            SECURITY
              │                     │                     │
        ┌─────┼─────┐         ┌─────┼─────┐       ┌─────┼─────┐
        │     │     │         │     │     │       │     │     │
       DC01  FS01  WEB01     DEV   RH   COMM    Wazuh Elastic
                                                     │
                                                Security Onion# documentation
