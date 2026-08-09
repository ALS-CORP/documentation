# ALS-CORP Security Model

## Status

**Target State**

This document defines the security model and core security
principles of the ALS-CORP enterprise cybersecurity laboratory.

The purpose of this document is to establish the security
principles that guide the architecture, infrastructure,
operations and future implementation of ALS-CORP.

Components and controls described here should not be interpreted
as implemented unless explicitly marked as implemented.

---

# 1. Security Objectives

The ALS-CORP security model aims to:

- Protect systems and identities
- Limit unauthorized access
- Reduce the impact of security incidents
- Detect suspicious activity
- Centralize security telemetry
- Support incident investigation
- Enable controlled offensive security testing
- Automate security controls where appropriate
- Provide a foundation for continuous security improvement

---

# 2. Defense in Depth

ALS-CORP follows a Defense in Depth strategy.

Defense in Depth means that security should not depend on a
single control or technology.

Multiple layers are used so that the failure or compromise of
one control does not automatically compromise the entire
environment.

Planned layers include:

- Perimeter firewall
- Network segmentation
- Identity and access controls
- Endpoint security monitoring
- Centralized logging
- Network intrusion detection
- Security monitoring
- Incident response
- Controlled offensive testing

---

# 3. Network Segmentation

The corporate environment is divided into logical security
zones using VLANs and network controls.

Planned segmentation includes:

### VLAN 10 — Servers

Contains critical server infrastructure such as:

- Domain Controller
- File Server
- Web Server

### VLAN 20 — Workstations

Contains corporate workstation systems.

### VLAN 99 — Security

Contains security monitoring and defensive infrastructure.

Planned components include:

- Wazuh
- Elastic
- Kibana
- Security Onion

The security network is intentionally separated from normal
corporate workloads to reduce the possibility of monitoring
infrastructure being compromised or tampered with during an
incident.

---

# 4. Least Privilege

ALS-CORP follows the principle of Least Privilege.

Users, services and systems should receive only the permissions
required to perform their intended functions.

Administrative privileges should be restricted and controlled.

Privileged access should be monitored and reviewed when
appropriate.

---

# 5. Identity and Access Control

Identity is considered a primary security boundary.

The planned Active Directory environment will provide centralized
identity and access management for the corporate environment.

Security controls include:

- Centralized authentication
- Group-based authorization
- Group Policy
- Administrative separation
- Controlled privileged access
- Authentication logging

Cloud identities will be managed separately through AWS IAM.

---

# 6. Centralized Logging

Security-relevant events should be collected and centralized.

Planned telemetry sources include:

- Windows event logs
- Sysmon
- Linux auditd
- Network security devices
- Firewall events
- CloudTrail
- Endpoint security telemetry
- Security infrastructure

Centralized logging enables correlation, investigation,
threat hunting and incident response.

The security infrastructure should be protected from unauthorized
modification whenever technically possible.

---

# 7. Security Monitoring

ALS-CORP will maintain centralized security monitoring through
the security infrastructure.

Planned technologies include:

- Wazuh
- Elastic
- Kibana
- Security Onion
- Suricata

Monitoring objectives include:

- Detect suspicious activity
- Identify anomalous behavior
- Correlate security events
- Support threat hunting
- Support incident investigation
- Generate security alerts

---

# 8. Zero Trust Principles

ALS-CORP adopts Zero Trust principles as an architectural
direction.

Zero Trust means that access should not be automatically trusted
simply because a user, device or service exists inside the
corporate network.

Security decisions should consider factors such as:

- Identity
- Authorization
- Network location
- Device context
- Required access
- Security policy

Zero Trust is considered an evolving architectural principle
rather than a single technology or product.

---

# 9. Red Team Isolation

The Red Team laboratory is intentionally isolated from the
corporate environment.

Planned components include:

- Kali Linux
- BloodHound
- Controlled C2 infrastructure

Offensive security activities must be performed only within
authorized and controlled environments.

The isolation exists to prevent offensive testing activities
from unintentionally affecting the corporate laboratory.

---

# 10. Blue Team Operations

The Blue Team is responsible for defensive security activities.

Planned capabilities include:

- Security monitoring
- Threat hunting
- Detection engineering
- Incident response
- Security investigation

Blue Team activities should use telemetry generated by the
corporate, network and cloud environments.

---

# 11. Cloud Security

The AWS environment will follow the same security principles
applied to the corporate environment.

Planned controls include:

- IAM
- GuardDuty
- CloudTrail
- VPC security controls
- Centralized audit logging
- Site-to-Site VPN

Cloud security controls should follow least privilege,
centralized visibility and continuous monitoring principles.

---

# 12. DevSecOps

Security should be integrated into the software and
infrastructure lifecycle.

Planned security practices include:

- Infrastructure as Code
- Static Application Security Testing (SAST)
- Dynamic Application Security Testing (DAST)
- Software Composition Analysis (SCA)
- Automated security checks
- CI/CD security controls

Planned technologies include:

- Terraform
- Ansible
- Docker
- Kubernetes
- GitHub Actions

---

# 13. Incident Response

ALS-CORP will use a structured approach to security incidents.

The planned lifecycle includes:

1. Detection
2. Analysis
3. Containment
4. Eradication
5. Recovery
6. Lessons Learned

Security telemetry and centralized logging will support
investigation and response activities.

---

# 14. Security Architecture Principles

The ALS-CORP security architecture follows these principles:

1. Defense in Depth
2. Network Segmentation
3. Least Privilege
4. Centralized Logging
5. Security Monitoring
6. Zero Trust principles
7. Controlled Offensive Testing
8. Security Automation
9. Continuous Improvement

---

# 15. Security Model Evolution

This security model represents the current target architecture.

As ALS-CORP evolves, security controls and architectural
decisions may be revised through documented changes.

Significant architectural changes should be recorded through
Architecture Decision Records (ADRs).