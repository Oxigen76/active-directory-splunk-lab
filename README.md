# Active Directory + Splunk Home Lab on AWS

[![en](https://img.shields.io/badge/lang-en-red.svg)](README.md)
[![ro](https://img.shields.io/badge/lang-ro-blue.svg)](README_RO.md)

A personal home lab that collects Windows event logs from a small Active Directory domain and centralises them in Splunk Enterprise. I built it on AWS in September 2025 to practise the log collection and troubleshooting work behind a SOC.

*🇷🇴 Disponibil și în [Română](README_RO.md)*

![Windows Ingestion Health dashboard in Splunk](screenshots/14-dashboard-main.png)

## Status

This table reflects the last lab journal, dated 19 September 2025.

| Area | Status | Evidence |
|------|--------|----------|
| AWS network (VPC, public subnet, internet gateway, security group) | ✅ Done | [Screenshot](screenshots/02-route-table.png) |
| AD domain `lab.local` with one domain controller and one member server | ✅ Done | [Report, 16 Sept](docs/journal/2025-09-16.md) |
| Splunk Enterprise on Ubuntu, with separate indexes per log type | ✅ Done | [Index design](docs/splunk-indexes.md) |
| Splunk Universal Forwarder on both Windows hosts | ✅ Done | [Summary, 19 Sept](docs/journal/2025-09-19.md) |
| "Windows Ingestion Health" dashboard | ✅ Done | [Dashboard XML](splunk/dashboards/windows_ingestion_health.xml) |
| Sysmon | ⏳ Planned: the `sysmon` index exists, but Sysmon is not recorded as installed | [Report, 18 Sept](docs/journal/2025-09-18.md) |
| Shuffle (SOAR) and response playbooks | ⏳ Planned | [Report, 18 Sept](docs/journal/2025-09-18.md) |
| Detection rules, alerts and attack simulation | ⏳ Planned | – |

The infrastructure was built by hand in the AWS console. The repository contains documentation, Splunk configuration and selected screenshots, not deployment code. The instances have since been deleted.

## Architecture

```mermaid
graph LR
    DC[Win-DC01<br/>Domain Controller + DNS] -->|Universal Forwarder| S[Splunk Enterprise<br/>Ubuntu, port 9997]
    WT[Win-Test<br/>Domain member] -->|Universal Forwarder| S
    WT <-->|Kerberos, LDAP, SMB, RPC| DC
    S --> D[Ingestion Health dashboard]
    S -.->|planned| A[Alerts]
    A -.->|planned| SH[Shuffle SOAR]
```

| Component | Details |
|-----------|---------|
| VPC / subnet | `10.0.0.0/16` / `10.0.1.0/24` (public), London region (`eu-west-2`) |
| Win-DC01 | Domain controller and DNS for `lab.local`, `10.0.1.86` |
| Win-Test | Windows Server 2022 domain member acting as a workstation |
| Splunk server | Ubuntu 22.04 with Splunk Enterprise, `10.0.1.136` |
| Security group | `Lab-SG`, shared by all instances |

### Log sources and indexes

| Windows log | Splunk index | Host |
|-------------|--------------|------|
| Security | `wineventlog_security` | Both |
| System | `wineventlog_system` | Both |
| Application | `wineventlog_application` | Both |
| DNS Server | `wineventlog_dns` | Win-DC01 |
| Directory Service | `wineventlog_directory` | Win-DC01 |
| Sysmon | `sysmon` (reserved) | – |

Forwarder inputs on Win-Test, from `Splunk_TA_windows/local/inputs.conf` (both hosts: [`splunk/inputs`](splunk/inputs)):

```ini
[WinEventLog://Security]
disabled = 0
index = wineventlog_security
start_from = oldest
renderXml = true

[WinEventLog://System]
disabled = 0
index = wineventlog_system
start_from = oldest

[WinEventLog://Application]
disabled = 0
index = wineventlog_application
start_from = oldest
```

## Problems I solved

| Problem | Cause | Fix |
|---------|-------|-----|
| Win-Test events did not reach the right indexes | `etc/system/local/inputs.conf` overrode the add-on's settings and forced another index | Backed up and removed the override, then confirmed with test events from `eventcreate` |
| "The trust relationship between this workstation and the primary domain failed" (error 1789) | Ports needed by Active Directory, including dynamic RPC, were blocked by the security group | Allowed traffic inside `Lab-SG`, then rejoined the domain |
| Domain user could not sign in over RDP (`0x2407`) | Local security policy did not allow the logon | Granted *Allow log on through Remote Desktop Services* to the Remote Desktop Users group |
| Forwarder rejected the admin login | Broken local credentials | Removed `passwd` and recreated the user with `user-seed.conf` |
| Dashboard XML was invalid | Unescaped `&` | Replaced it with `&amp;` |

## Evidence

| Step | Screenshot |
|------|------------|
| Initial security group rules | [03](screenshots/03-security-group.png) |
| Domain join fails | [06](screenshots/06-domain-join-error.png) |
| SMB port blocked, then open | [07](screenshots/07-smb-port-blocked.png), [08](screenshots/08-smb-port-open.png) |
| Both hosts listed in the domain | [09](screenshots/09-domain-computers.png) |
| Forwarder configuration, checked with `btool` | [12](screenshots/12-inputs-win-dc01.png), [13](screenshots/13-btool-check.png) |
| Dashboard panels | [14](screenshots/14-dashboard-main.png), [15](screenshots/15-dashboard-details.png) |

The [build walkthrough](docs/build-walkthrough.md) shows the whole lab step by step, with 37 screenshots.

I created the test account solely for this lab. It represents a fictional user. I masked or removed AWS IDs, the account number, public IP addresses and passwords from the published material.

The [dashboard XML](splunk/dashboards/windows_ingestion_health.xml) matches the version in the journal and contains four of the eight panels shown in the screenshots.

## Known limitations

- **Broad internal access:** `Lab-SG` was opened to all traffic between its members to fix the domain join. The better approach, noted in the journals but not recorded as applied, is to list the AD ports explicitly and restrict the dynamic RPC range.
- **Manual setup:** there is no Infrastructure as Code, so the lab cannot be rebuilt from this repository alone.
- **Logon monitoring:** [Screenshot 14](screenshots/14-dashboard-main.png) shows successful logons (4624) on both Windows hosts. The chart also queries failed logons (4625), but only the Success series is visible in that time window. I did not implement or test a rule to alert on repeated failed logons.
- **Small scale:** there are two Windows hosts and one test user, with low event volumes.

## Next steps

- [ ] Install Sysmon on both Windows hosts and send its events to the `sysmon` index
- [ ] Replace the all-traffic rule with explicit AD ports
- [ ] Write and test a first detection: repeated failed logons (Event ID 4625)
- [ ] Connect Splunk to Shuffle and build one account-lockout playbook, with human approval
- [ ] Simulate that scenario in the lab and document the result
- [ ] Move the configuration into versioned files, then describe the infrastructure as code

## What I practised

- Building a small AWS network and controlling access with security groups
- Setting up Active Directory: domain join, OUs, users and DNS
- Configuring Splunk indexes, Universal Forwarders and a dashboard
- Diagnosing problems with `Test-NetConnection`, `nltest`, `nslookup` and `btool`
- Keeping a daily technical journal

## Repository structure

```text
active-directory-splunk-lab/
├── README.md, README_RO.md   Documentation in English and Romanian
├── docs/
│   ├── build-walkthrough.md  Step-by-step build with screenshots (also in Romanian)
│   ├── journal/              Daily lab journals (in Romanian)
│   └── splunk-indexes.md     Index design (in Romanian)
├── splunk/
│   ├── dashboards/           Dashboard XML
│   └── inputs/               Forwarder configuration per host
└── screenshots/              15 selected screenshots, plus 22 in walkthrough/
```

## Contact

**Dragoș Victor** · [GitHub](https://github.com/Oxigen76) · [LinkedIn](https://www.linkedin.com/in/dragos-n-9430b1274)

This is a learning project, run in a personal lab.
