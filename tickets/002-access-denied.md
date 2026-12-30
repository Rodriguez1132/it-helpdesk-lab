# Ticket #002: Access denied when changing settings

**Date:** 2026-12-29
**Machine:** Windows 11 VM
**Reported symptom:** When trying to make changes to the firewall, specifically, access to port 443 is denied for making changes.

**Diagnosis:**
1. New-NetFirewallRule access was denied → admin access was not working 
2. Whoami /groups was used → Access medium 
3. Ran Whoami /groups in the admin window → Access high

**Root cause:** When running the script the first time, Windows ran the program with normal permissions by default.

**Fix:** To fix this issue, we had to run the script as an administrator, specifically at a high level to gain access and make changes.

**Prevention / best practice:** Despite this causing problems, it is a smart way to keep the system safe. This is where the principle of least privilege comes in.
Regular users should have standard accounts to perform everyday tasks, while admins should have administrative accounts to make important changes.

**Screenshots:**
![Error](../002-access-denied.png)
![Medium level](../002-medium.png)
![High level](../002-high.png)
![Success](../002-success.png)
