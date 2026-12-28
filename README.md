# Windows Server 2022 & Active Directory Homelab (`homelab.local`)

## Overview
A 20-module, hands-on on-premises enterprise lab built in **VMware Workstation** covering Active Directory Domain Services (AD DS), networking (DNS/DHCP), Group Policy, file server security (NTFS/FSRM), PowerShell automation, WinRM, IIS, firewall administration, backup recovery, and performance monitoring.

---

## Lab Environment
* **Domain Controller:** `WIN-DC01` (Windows Server 2022 Desktop Experience) — `192.168.230.10`
* **Client Workstation:** `WIN11-WS01` (Windows 11 Pro 25H2 + vTPM)
* **AD Domain:** `homelab.local`
* **DHCP Scope:** `192.168.230.50 – 192.168.230.100` (`Corp_Workstations`)

---

## Modules Completed (20/20)

### Phase 1: Core Infrastructure & Domain Setup
1. **VMware Windows Server 2022 Deployment:** Built `WIN-DC01` (Desktop Experience), bypassed Easy Install, installed VMware Tools, and captured baseline snapshots.
2. **Initial Server Configuration:** Configured static IP (`192.168.230.10`, resolved subnet mismatch), DNS, IST timezone, RDP + Firewall rules, and renamed the host to `WIN-DC01`.
3. **AD DS & Domain Controller Promotion:** Resolved blank local Administrator password prerequisite, promoted `WIN-DC01` to `homelab.local`, and verified `NTDS`, `DNS`, `Netlogon`, `SYSVOL`, and `NETLOGON`.
4. **DNS Forwarders & AD Structure:** Configured `8.8.8.8` / `1.1.1.1` forwarders; built `Corp > IT, HR, Workstations` OUs, domain users (`rahul.it`, `priya.hr`), and security groups (`GG_IT_Support`, `GG_HR_Staff`).
5. **Windows 11 Deployment & Domain Join:** Built `WIN11-WS01` (Win 11 Pro 25H2 + vTPM), resolved ICMP firewall block and IPv6 DNS override, joined `homelab.local`, and verified login as `priya.hr`.

### Phase 2: Group Policy, File Services & Networking
6. **Group Policy (GPO) Management:** Created `GPO_HR_BlockControlPanel` linked to the `HR` OU; debugged Computer vs. User Configuration scoping and verified via `gpresult /r` and Registry.
7. **File Shares, NTFS Permissions & GPO Drive Mapping:** Shared `C:\Shares\HR_Data`, locked down NTFS (disabled inheritance, granted `GG_HR_Staff` Modify), mapped `H:` via `GPO_HR_MapDrive`, and resolved a local vs. UNC path error using Event Viewer (**Event ID `4117`**).
8. **DHCP Server & IP Lease Management:** Disabled VMware VMnet8 DHCP, installed and authorized DHCP on `WIN-DC01`, created the `Corp_Workstations` scope (`192.168.230.50–100`), and verified a live lease on `WIN11-WS01`.
9. **PowerShell Automation for AD:** Bulk-provisioned 3 users (`amit.it`, `neha.hr`, `rohan.it`) from `new_hires.csv` into target OUs/groups and exported `AD_Audit_Report.csv`.
10. **Security Auditing & Log Analysis:** Configured Account Lockout Policy (3 invalid attempts), triggered lockout on `amit.it`, traced **Event ID `4740` / `4771`** back to `WIN11-WS01`, and unlocked the account via PowerShell.

### Phase 3: Remote Administration, DR & Advanced Services
11. **Remote Server Administration (WinRM):** Enabled PS Remoting on `WIN-DC01` and executed `Test-WSMan`, `Enter-PSSession`, and `Invoke-Command` health checks from `WIN11-WS01`.
12. **AD Disaster Recovery (Recycle Bin):** Enabled Active Directory Recycle Bin, simulated deleting `rohan.it`, and restored the account live with all group memberships intact.
13. **Advanced DNS Management:** Created Reverse Lookup Zone (`230.168.192.in-addr.arpa`), PTR record (`192.168.230.10`), and CNAME alias (`files.homelab.local`).
14. **File Server Resource Manager (FSRM):** Applied a **100 MB Hard Quota** and **Active File Screen** (blocking `.exe`) on `HR_Data`; verified `notepad.exe` paste block on `H:`.

### Phase 4: Web Services, Firewall, Storage & Monitoring
15. **Internal Web Server (IIS) & Intranet:** Installed IIS, hosted a custom `index.html` in `wwwroot`, created `intranet.homelab.local` CNAME, and verified access from `WIN11-WS01`.
16. **Windows Defender Firewall (`wf.msc`):** Created inbound block rule (`Lab_Block_HTTP_80`), verified intranet timeout, and disabled the rule to restore service.
17. **Storage & Disk Management:** Attached a 20 GB virtual disk in VMware, initialized as GPT, and formatted NTFS as `Backup_Data (E:)`.
18. **Windows Server Backup & Recovery:** Backed up `HR_Data` to `E:`, permanently deleted `Important_Payroll.txt`, and performed live file recovery.
19. **Server Performance Monitoring:** Inspected listening ports (`53`, `80`, `5985`) in Resource Monitor and ran a `Lab_Server_Baseline` Data Collector Set in PerfMon.
20. **Task Scheduler & Automation:** Created `HealthCheck.bat` and scheduled `Daily_Server_Health_Check` (run whether logged on or not, highest privileges), verifying `0x0` exit code and `E:\Health_Report.txt`.

---

## Key Troubleshooting Highlights
* **Domain Join Failure:** Fixed ICMP firewall block and IPv6 DNS override on `WIN11-WS01` so it resolved `homelab.local` via `192.168.230.10`.
* **GPO Drive Mapping Error:** Used Event Viewer (**Event ID `4117`**) to catch and fix a local path vs. UNC path mismatch.
* **Account Lockout Investigation:** Correlated **Event ID `4740` & `4771`** on `WIN-DC01` to pinpoint the exact source workstation (`WIN11-WS01`).
* **Firewall Validation:** Confirmed inbound port `80` blocking via `wf.msc` (`Lab_Block_HTTP_80`) and verified restoration after disabling the rule.

---

## Verification & Proof

### 1. Active Directory OU Structure, Users & Security Groups (Modules 3, 4, 9, 12)
![ADUC Structure](screenshots/01-aduc-ou-users.png)

### 2. DNS Zones, CNAME Records & DHCP Leases (Modules 2, 4, 8, 13)
![DNS and DHCP Configuration](screenshots/02-dns-dhcp.png)

### 3. Group Policy, Mapped `H:` Drive & FSRM Enforcement (Modules 5, 6, 7, 14)
![GPO Drive Mapping and FSRM](screenshots/03-gpo-drive-fsrm.png)

### 4. Account Lockout Investigation — Event ID `4740` (Module 10)
![Event ID 4740 Lockout Trace](screenshots/04-event-4740-lockout.png)

### 5. WinRM PowerShell Remoting Connectivity (Modules 9, 11)
![WinRM Test-WSMan Output](screenshots/05-winrm-powershell.png)

### 6. Internal IIS Intranet Portal (`http://intranet.homelab.local`) (Modules 15, 16)
![IIS Intranet Verification](screenshots/06-iis-intranet.png)

### 7. Task Scheduler (`0x0`) & Automated Health Report on `E:` (Modules 17–20)
![Backup and Task Scheduler](screenshots/07-backup-task-scheduler.png)
