# Build walkthrough

[![en](https://img.shields.io/badge/lang-en-red.svg)](build-walkthrough.md)
[![ro](https://img.shields.io/badge/lang-ro-blue.svg)](build-walkthrough_RO.md)

This page follows the lab in the order I built it, between 14 and 19 September 2025, with one screenshot per step. Each caption says only what the screenshot shows. The [README](../README.md) has the summary, and the [journals](journal) have the details for each day.

I took about 130 screenshots while building the lab. This page uses 37 of them. I left out the ones that showed passwords or a private key, and the ones that only repeated installer screens. In the rest, I covered AWS resource IDs, the account number, public IP addresses, the test user's password and the Windows device and product IDs. Private addresses in `10.0.1.0/24` are left visible because the lab no longer exists.

## 1. AWS network (14 September)

**VPC.** One VPC, `Lab-SIEM-SOAR-VPC`, with the range `10.0.0.0/16`.

![Create VPC form](../screenshots/01-create-vpc.png)

**Subnet.** One public subnet, `10.0.1.0/24`, in London (`eu-west-2a`).

![Create subnet form](../screenshots/walkthrough/w01-subnet.png)

**Internet gateway.** `Lab-IGW` is created and attached to the VPC.

![Attach internet gateway to the VPC](../screenshots/walkthrough/w02-attach-internet-gateway.png)

**Route table.** The default route `0.0.0.0/0` points to the internet gateway.

![Route table with a default route to the internet gateway](../screenshots/02-route-table.png)

**Security group.** `Lab-SG` starts with inbound rules limited to my own IP address.

![Initial security group rules](../screenshots/03-security-group.png)

## 2. Splunk server on Ubuntu (14 September)

**Launch settings.** A cloud-config script sets the hostname, installs a few tools and adds a 1 GB swap file. The instance is a `t2.micro` with 1 GB of memory, which is small for Splunk.

![User data script for the Ubuntu instance](../screenshots/walkthrough/w05-user-data-ubuntu.png)

**First login.** SSH login to `splunk-ubuntu`, with the private address `10.0.1.136`.

![Ubuntu welcome message after the first SSH login](../screenshots/walkthrough/w06-first-ssh-login.png)

**Splunk download.** Splunk Enterprise 10.0.0 is downloaded with `wget`.

![wget downloading the Splunk Enterprise package](../screenshots/walkthrough/w07-download-splunk.png)

**Cost control.** My note on this screenshot says the instances must be stopped at the end of each day.

![Stop instance dialog in the EC2 console](../screenshots/walkthrough/w08-stop-instance.png)

## 3. Domain controller (15 September)

**Windows Firewall.** Inbound rules for Kerberos (TCP and UDP 88) are added in PowerShell. Similar rules were added for DNS, LDAP and Kerberos password change.

![New-NetFirewallRule for Kerberos](../screenshots/walkthrough/w11-firewall-kerberos.png)

**AD DS role.** The role is selected in the Add Roles and Features wizard, then installed.

![Select server roles, Active Directory Domain Services highlighted](../screenshots/walkthrough/w10-select-ad-ds-role.png)

![AD DS installation in progress](../screenshots/04-install-ad-ds.png)

## 4. Access without open ports (16 September)

**IAM role.** `EC2-SSM-CloudWatch-Role` carries two AWS managed policies: Systems Manager core and the CloudWatch agent.

![IAM role with the two managed policies](../screenshots/walkthrough/w03-iam-role-ssm.png)

**Session Manager.** After the role is attached to the instance, the Connect page offers Session Manager.

![Session Manager tab on the EC2 Connect page](../screenshots/walkthrough/w04-session-manager.png)

## 5. Win-Test and the domain join (16 and 17 September)

**Launch settings.** A PowerShell script renames the server to `Win-Test`, enables the Remote Desktop firewall rule and updates the SSM agent.

![User data script for the Windows instance](../screenshots/walkthrough/w13-user-data-windows.png)

**Elastic IPs.** Each of the three hosts has its own Elastic IP, so its public address does not change after a restart.

![Three Elastic IP addresses, one per host](../screenshots/walkthrough/w14-elastic-ips.png)

**DNS.** With the domain controller set as DNS server, Win-Test resolves `lab.local` and `Win-DC01.lab.local` to `10.0.1.86`.

![nslookup for lab.local and Win-DC01.lab.local](../screenshots/walkthrough/w15-dns-lookup.png)

**LDAP and Kerberos.** Ports 389 and 88 on the domain controller answer.

![Test-NetConnection to ports 389 and 88 succeeds](../screenshots/walkthrough/w16-ad-ports-open.png)

**The join fails.** The domain join returns "The specified network name is no longer available".

![Domain join error](../screenshots/06-domain-join-error.png)

**Cause.** Port 445 (SMB) on the domain controller does not answer.

![Test-NetConnection to port 445 fails](../screenshots/07-smb-port-blocked.png)

**Fix.** After the security group rule is added, port 445 answers.

![Test-NetConnection to port 445 succeeds](../screenshots/08-smb-port-open.png)

**Joined.** Win-Test reports its full name as `Win-Test.lab.local`, and the domain lists both computers.

![Windows About page showing Win-Test.lab.local](../screenshots/walkthrough/w17-joined-domain.png)

![Get-ADComputer lists WIN-DC01 and WIN-TEST](../screenshots/09-domain-computers.png)

## 6. Directory objects (17 September)

**Organisational unit.** A `Workstations` OU is created next to the default `Domain Controllers`.

![Get-ADOrganizationalUnit output](../screenshots/05-organizational-units.png)

**Test user.** `dtrunk` is created with `New-ADUser` and must change the password at first logon. The account is fictional and existed only in this lab.

![New-ADUser and Get-ADUser for the test account](../screenshots/walkthrough/w12-create-test-user.png)

**Remote Desktop.** The test user is added to the local Remote Desktop Users group on Win-Test.

![net localgroup adds LAB\dtrunk to Remote Desktop Users](../screenshots/10-rdp-group.png)

## 7. Indexes and forwarders (17 and 18 September)

**Forwarder download.** The Universal Forwarder 10.0.0 installer is downloaded on Win-Test with `Invoke-WebRequest`.

![Invoke-WebRequest downloading the Universal Forwarder](../screenshots/walkthrough/w18-download-forwarder.png)

**Indexes page.** The Indexes page in Splunk Web, where I added one index per log type.

![Indexes page in Splunk Web](../screenshots/walkthrough/w09-default-indexes.png)

![New Index form for wineventlog_security](../screenshots/11-create-security-index.png)

**Inputs before the change.** `inputs.conf` on Win-Test does not name an index yet.

![inputs.conf on Win-Test without index names](../screenshots/walkthrough/w19-inputs-win-test.png)

**Inputs after the change.** On Win-DC01, each log now goes to its own index.

![inputs.conf on Win-DC01 with index names](../screenshots/12-inputs-win-dc01.png)

**Check.** `btool` shows which file each setting comes from.

![btool output listing the active inputs](../screenshots/13-btool-check.png)

## 8. Dashboard (19 September)

**New dashboard.** "Windows Ingestion Health" is created as a Classic dashboard.

![Create New Dashboard dialog](../screenshots/walkthrough/w20-create-dashboard.png)

**Panels.** Event counts per index and host, forwarder throughput, logons and the most frequent Security event codes.

![Dashboard, first row of panels](../screenshots/14-dashboard-main.png)

![Dashboard, service state changes and DNS and Directory events](../screenshots/15-dashboard-details.png)

**Forwarder warnings.** This panel reads the forwarders' own logs. It shows the Win-Test forwarder rejecting a seed password that was too short, which is the login problem listed in the README.

![Forwarder warnings and errors panel](../screenshots/walkthrough/w21-forwarder-warnings.png)

## 9. Prepared for later (23 September)

**Security group for an attack machine.** The form for `sg-attacker-lab` allows SSH only from my IP address and limits outbound traffic to HTTPS, HTTP and DNS.

![Create security group form for sg-attacker-lab](../screenshots/walkthrough/w22-attacker-security-group.png)

This is where the lab stopped. The journals end on 19 September and do not record any attack simulation, so detections, alerts and attack tests remain planned work, as the README says.
