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

Security Principles
Defense in Depth

Multiple independent security controls are deployed
throughout the environment.

Network Segmentation

Enterprise systems are separated into dedicated network
segments according to their function and security
requirements.

Least Privilege

Access should be granted according to business and
security requirements.

Zero Trust

No network segment is implicitly trusted solely because
of its location.

Tamper-Evident Logging

Security telemetry is centralized in a dedicated security
segment to reduce the ability of compromised endpoints
to manipulate their own evidence.

Project Structure
ALS-CORP/
│
├── documentation/
├── infrastructure/
├── active-directory/
├── blue-team/
├── red-team/
├── devsecops/
├── cloud/
└── diagrams/

Methodology

The project follows an iterative engineering approach.

Each implementation should produce:

Requirement
Issue
Implementation
Testing
Evidence
Documentation
Commit
Review
Learning Philosophy

ALS-CORP is not intended to demonstrate theoretical
knowledge alone.

Every major concept should be reinforced through practical
implementation, experimentation and documentation.

Author

Aisson Luciano Sobrinho

Software Engineering Student
Cybersecurity — Offensive Security / Blue Team / Security Engineering

Status

🚧 Active Development

Current phase:

Sprint 0 — Foundation

Next phase:

Sprint 1 — Infrastructure & Network Foundation

