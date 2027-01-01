# Ticket #003: Websites won't load by name

**Date:** 2027-01-01
**Machine:** Windows 11 VM
**Reported symptom:** When using Edge, webpages will not load 

**Diagnosis:**
1. When pinging websites by name, the request could not be made
2. When pinging the IP address, all stats returned normally 
3. Nslookup returned an unknown server and DNS

**Root cause:** DNS was set to manual, where the server address was set incorrectly; it doesn't affect IP addresses 

**Fix:** I went into the DNS settings and changed the address to automatic instead of Manual

**Prevention/notes:** Automatic (DHCP) helps assign an IP address, so in case the DNS fails, there is still an IP address to use as a backup, and setting it to automatic helps the DNS server get the address from DHCP

**Screenshots:**
![DNS failing](../003-dns-fail.png)
![Ping by IP works](../003-ping-ip.png)
![DNS settings fixed](../003-dns-settings-fixed.png)
![Fixed](../003-fixed.png)
