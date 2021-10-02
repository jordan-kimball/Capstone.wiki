OSSIM set up via ISO (standalone debian x64 install)

## Host IDS Agents (HIDS)
### Windows
Windows uses a local HIDS agent deployed on each host.  
**Prereqs:**

  1.   Go to Control Panel > Folder Options > View.
1.     Deselect Use Sharing Wizard (Recommended).
1.     Go to Control Panel > System and Security > Windows Firewall > Advanced Settings > Inbound Rules.
1.     Enable File and Printer Sharing (SMB-In).
1.     Enable Windows Management Instrumentation (WMI) entry.
1.     Go to Control Panel > User Accounts > Change User Account Control Settings.
1.     Move the slider to Never notify.

1.     Open Group Policy.
1.         Go to Local Policies > Security Options
1.         Set Network access: Shares that can be accessed anonymously to IPC.
1.         Set User Account Control: Run all administrators in Admin Approval Mode to Disabled (recommended).
1.     Apply changes and restart the machine.
**Deployment:**
    Go to Environment > Assets & Groups > Assets.
    Select the asset(s) you want to edit. For assistance, see Selecting Assets in Asset List View.

    Click Actions, and then Deploy HIDS Agents.

    The Deploy HIDS Agents screen appears.

    Type your MS Windows login credentials. Domain is optional, but the user accounts must have administrator privileges.
    Click Deploy.

    USM Appliance deploys HIDS agents on the selected asset(s). For every deployment attempt, the system generates a message in the Message Center with the outcome.
