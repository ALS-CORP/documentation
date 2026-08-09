# ALSCORP Target Enterprise Architecture

## Status

**Target State**

This document describes the intended final architecture
of the ALSCORP environment.

Components described here should not be interpreted as
implemented unless explicitly marked as such.

---

# 1. Cloud

## AWS

Components:

- IAM
- GuardDuty
- VPC
- EC2
- CloudTrail
- S3
- Site-to-Site VPN
- GitHub Actions

Purpose:

Provide cloud workloads and security controls integrated
with the corporate environment.

---

# 2. Perimeter

## Firewall

Technology:

- pfSense

Responsibilities:

- Network routing
- Firewall policies
- NAT
- VLAN routing
- Access control

## IDS/IPS

Technology:

- Suricata

Purpose:

Network traffic inspection and threat detection.

---

# 3. Corporate Network

## VLAN 10 — Servers

Systems:

- DC01
- FS01
- WEB01

Security telemetry:

- Sysmon
- auditd

---

## VLAN 20 — Workstations

Systems:

- WKS-DEV
- WKS-QA
- WKS-RH
- WKS-FIN
- WKS-COMERCIAL

Security controls:

- GPO
- Sysmon

---

## VLAN 99 — Security

Security infrastructure:

- Wazuh Manager
- Elastic
- Kibana
- Security Onion

Purpose:

Centralized monitoring, detection and security operations.

---

# 4. Red Team Laboratory

The Red Team laboratory is isolated from the corporate
environment.

Components:

- Kali Linux
- BloodHound
- Controlled C2 infrastructure

Purpose:

Authorized offensive security testing.

---

# 5. Blue Team

Capabilities:

- Threat Hunting
- Detection Engineering
- Incident Response
- Security Monitoring

---

# 6. DevSecOps

Components:

- Terraform
- Ansible
- Docker
- Kubernetes
- SAST
- DAST
- SCA
- GitHub Actions

---

# 7. Security Principles

The architecture implements:

- Defense in Depth
- Network Segmentation
- Least Privilege
- Centralized Logging
- Monitoring
- Controlled Offensive Testing
- Infrastructure as Code
- Security Automation
- Zero Trust principles