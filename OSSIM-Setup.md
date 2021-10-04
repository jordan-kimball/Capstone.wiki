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

### Deployment (Windows)
1. Go to Environment > Assets & Groups > Assets.
1. Select the asset(s) you want to edit. For assistance, see Selecting Assets in Asset List View.
1. Click Actions, and then Deploy HIDS Agents.
1. The Deploy HIDS Agents screen appears.
1. Type your MS Windows login credentials. Domain is optional, but the user accounts must have administrator privileges.
1. Click Deploy. (Takes a couple mins, be patient)
1. Outcome will be displayed in inbox (top right mail envelope) once completed

### Deployment (Linux)
1. Check that machine IP shows up under Environment > Assets & Groups
1. Go to Environment > Detection
1. Go to Agents > Agent Control > Add Agent > Networks > Select Network > Select IP of Box > Save
1. Click on key in actions column (Far right) and copy
1. Launch `/var/ossec/bin/manage_agents` on linux box, import key, paste in key, yes, quit
    1. **Note:** On some installations, Centos, for example, the command may be manage_client instead of manage_agents. 
1. Edit `/var/ossec/etc/ossec-agent.conf` to change the server IP address to the USM Appliance. For me the only fle was ossec.conf and not ossec-agents.conf, so I edited that one instead.  Not sure why.
1. Start the HIDS agent if it is not already running:`service ossec start` and `chkconfig ossec-hids on` (second command was not working for me since ubuntu does not use chkconfig anymore.  This configured fine without the second command.)
1. On the USM Appliance, go to Environment > Detection, click HIDS Control, and then HIDS Service> Restart. 

See: https://cybersecurity.att.com/documentation/usm-appliance/asset-management/deploying-hids-agents.htm 

### Firewall Support
OSSIM generally doesnt really support firewalls very well, support is spotty.  From what I saw on forums it is recommended to just use snort and forward if necessary to ossim from there.  