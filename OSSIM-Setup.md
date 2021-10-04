OSSIM set up via ISO (standalone debian x64 install)
## Asset Adding
OSSIM is pretty good from what ive seen on autodetecting devices on the same subnet.  You can add assets manually as well if needed.  

## Host IDS Agents (HIDS) Setup

### Linux (Ubuntu 20.04 LTS)
Download Relavent agent from: https://www.ossec.net/download-ossec/

For Ubuntu: 
```
wget -q -O - https://updates.atomicorp.com/installers/atomic | sudo bash
sudo apt-get update
sudo apt-get install ossec-hids-agent
```

### Windows Server
local HIDS agent deployed on each host

1. Go to Control Panel > Windows Firewall > Advanced Settings > Inbound Rules.
1. Enable File and Printer Sharing (SMB-In).
1. To allow NTLMv2 security, run gpedit.msc.
1. Go to Local Security > Computer Configuration > Windows Settings > Security Settings > Local Policies > Security Options and change these settings.
    1. Network Security: Minimum session security for NTLMSPP based (including secure RPC) clients, select
        1. Require NTLMv2 session security
        1. Require 128-bit encryption
    1. Network Security: Minimum session security for NTLMSPP based (including secure RPC) servers, select
        1. Require NTLMv2 session security
        1. Require 128-bit encryption 
    1. Network Security: LAN Manager Authentication level, select
        1. Send NTLMv2 response only\refuse LM & NTLM


### Windows Workstation (Pro)
local HIDS agent deployed on each host

1. Go to Control Panel > File Explorer Options > View.
1. Deselect Use Sharing Wizard (Recommended).
1. Go to Control Panel > System and Security > Windows Firewall > Advanced Settings > Inbound Rules.
    1. Enable File and Printer Sharing (SMB-In).
    1. Enable Windows Management Instrumentation (WMI) entry.
1. Go to Control Panel > User Accounts > Change User Account Control Settings.
1. Move the slider to Never notify.
1. Open Group Policy.
    1. Go to Computer Config > Windows Settings > Security Settings > Local Policies > Security Options
    1. Set Network access: Shares that can be accessed anonymously to IPC.
    1. Set User Account Control: Run all administrators in Admin Approval Mode to Disabled (recommended).
1. Apply changes and restart the machine.

**Note:** The Winexe installation utility may trigger a false positive alert as a “potential hacking tool” during an authorized application installation, even though the Winexe remote installation is an authorized action. In this instance, the best practices are to either whitelist the IP address of USM Appliance, or temporarily disable the antivirus software during the installation. 

**Troubleshooting**

Was having issues getting the windows workstation connected, suspected it was a firewall issue.  Enabled firewall logging ([See Here](https://windowsreport.com/is-windows-firewall-blocking-port-program/)) and saw that traffic was being blocked.

![](https://github.com/jordan-kimball/Capstone/blob/main/image.png)  

Added a custom rule to allow incoming traffic from 192.168.121.200 on port 135 as well as a allow ICMP from 192.168.121.200 (for availability checks) and it worked.  Not sure why they were being blocked.

### Deployment
1. Go to Environment > Assets & Groups > Assets.
1. Select the asset(s) you want to edit. For assistance, see Selecting Assets in Asset List View.
1. Click Actions, and then Deploy HIDS Agents.
1. The Deploy HIDS Agents screen appears.
1. Type your MS Windows login credentials. Domain is optional, but the user accounts must have administrator privileges.
1. Click Deploy. (Takes a couple mins, be patient)
1. Outcome will be displayed in inbox (top right mail envelope) once completed


See: https://cybersecurity.att.com/documentation/usm-appliance/asset-management/deploying-hids-agents.htm 
