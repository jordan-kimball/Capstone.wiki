OSSIM set up via ISO (standalone debian x64 install)

## Host IDS Agents (HIDS)
### Windows
Windows uses a local HIDS agent deployed on each host.  
**Prereqs:**
    Go to Control Panel > Folder Options > View.
    Deselect Use Sharing Wizard (Recommended).
    Go to Control Panel > System and Security > Windows Firewall > Advanced Settings > Inbound Rules.
    Enable File and Printer Sharing (SMB-In).
    Enable Windows Management Instrumentation (WMI) entry.
    Go to Control Panel > User Accounts > Change User Account Control Settings.
    Move the slider to Never notify.

    Open Group Policy.
        Go to Local Policies > Security Options
        Set Network access: Shares that can be accessed anonymously to IPC.
        Set User Account Control: Run all administrators in Admin Approval Mode to Disabled (recommended).
    Apply changes and restart the machine.
**Deployment:**
    Go to Environment > Assets & Groups > Assets.
    Select the asset(s) you want to edit. For assistance, see Selecting Assets in Asset List View.

    Click Actions, and then Deploy HIDS Agents.

    The Deploy HIDS Agents screen appears.

    Type your MS Windows login credentials. Domain is optional, but the user accounts must have administrator privileges.
    Click Deploy.

    USM Appliance deploys HIDS agents on the selected asset(s). For every deployment attempt, the system generates a message in the Message Center with the outcome.
