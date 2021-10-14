# OSSIM File Integrity
OSSIM uses a system file check that scans for new files.  This runs at a regular interval, default to 20 hours.  OSSIM cannot detect new files unless a full scan is completed.  Once a file is spotted in a directory flagged for integrity montioring, file modifications are monitored in near real time.  
https://cybersecurity.att.com/documentation/usm-appliance/ids-configuration/file-integrity-monitoring.htm 

Local config file at `C:\Program Files (x86)\ossec-agent\ossec.conf`

```
<syscheck>

    <!-- Default frequency, every 20 hours. It doesn't need to be higher
      -  on most systems and one a day should be enough.
      -->
    <frequency>60</frequency>

    <!-- By default it is disabled. In the Install you must choose
      -  to enable it.
      -->
    <disabled>no</disabled>
    <directories realtime="yes" check_all="yes">C:\Users/local-admin/Documents</directories>
</syscheck>
```