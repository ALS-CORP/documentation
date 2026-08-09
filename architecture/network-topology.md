# ALS-CORP Network Topology

## Status

**Target State**

This document describes the intended network topology of the
ALS-CORP enterprise cybersecurity laboratory.

The topology represents the planned logical relationship
between the cloud, perimeter, corporate network, security
infrastructure and isolated Red Team environment.

Components described here should not be interpreted as
implemented unless explicitly marked as implemented.

---

# 1. High-Level Topology

```text
                         +----------------------+
                         |      AWS CLOUD       |
                         |----------------------|
                         | IAM / GuardDuty      |
                         | VPC / EC2            |
                         | CloudTrail / S3      |
                         | GitHub Actions       |
                         +----------+-----------+
                                    |
                              IPsec VPN
                                    |
                         +----------v-----------+
                         |      PERIMETER       |
                         |----------------------|
                         | pfSense              |
                         | Suricata IDS/IPS     |
                         +----------+-----------+
                                    |
              +---------------------+---------------------+
              |                     |                     |
              v                     v                     v
       +-------------+       +-------------+       +-------------+
       |   VLAN 10   |       |   VLAN 20   |       |   VLAN 99   |
       |   SERVERS   |       | WORKSTATIONS|       |  SECURITY   |
       +------+------+       +-------------+       +------+------+
              |                                         |
        +-----+-----+                           +-------+-------+
        |     |     |                           |       |       |
       DC01  FS01  WEB01                      Wazuh  Elastic  Security
                                                               Onion

                         +----------------------+
                         |    RED TEAM LAB      |
                         |       ISOLATED       |
                         |----------------------|
                         | Kali Linux           |
                         | BloodHound           |
                         | Controlled C2        |
                         +----------------------+