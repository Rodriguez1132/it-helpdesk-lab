# Ticket #001: Websites won't load

**Date:** 2026-12-08
**Machine:** Windows 11 VM
**Reported symptom:** User says "the internet is down" — no websites load in Edge.

**Diagnosis:**
1. `ping google.com` succeeded → network connection and DNS working.
2. `Test-NetConnection google.com -Port 80` succeeded → HTTP traffic allowed.
3. `Test-NetConnection google.com -Port 443` failed → HTTPS specifically blocked.
4. Checked outbound firewall rules → found a rule blocking TCP port 443.

**Root cause:** An outbound Windows Firewall rule was blocking HTTPS (port 443). Since almost all websites use HTTPS, nothing loaded.

**Fix:** Removed the rule with `Remove-NetFirewallRule`, then confirmed port 443 connected successfully and websites loaded.

**Prevention:** Restrict who can change firewall rules (admin rights only) and review rule changes.

**Screenshots:**
![Port 443 blocked](../443-blocked.png)
![Port 443 fixed](../443-fixed.png)
