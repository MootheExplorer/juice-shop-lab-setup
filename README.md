juice-shop-lab-setup# Authorised Lab Rules of Engagement (RoE)

1. Target & Scope
- In-Scope Target: OWASP Juice Shop (Docker container: `bkimminich/juice-shop`)
- In-Scope Address / Port:`http://127.0.0.1:3000` (loopback-only inside Kali Linux VM)
- Testing Machine: Kali Linux VM on Oracle VirtualBox (NAT / NAT Network)
- Out of Scope: The Windows host OS, other virtual machines not listed above, local Wi-Fi/LAN devices, and any public/external websites or IP addresses.

2. Allowed Techniques
- Passive and active reconnaissance strictly against `127.0.0.1:3000`
- Manual web application testing (e.g., intercepting proxy via Burp Suite, browser dev tools)
- Automated vulnerability scanning throttled for local stability
- Testing for common OWASP Top 10 vulnerabilities (e.g., SQL injection, XSS, broken authentication, IDOR, security misconfigurations)

3. Exclusions & Restrictions
- No testing or scanning outside the `127.0.0.1:3000` target
- No Denial of Service (DoS) or stress/load testing against the host or container
- No attempts to escape the Docker container or pivot to the host OS / local network
- No real personal data, credentials, or third-party APIs used during testing

4. Stop Conditions & Recovery
Testing must pause or stop immediately if any of the following occur:
- Unintended crash or instability: The Juice Shop container, Docker daemon, or Kali VM becomes unresponsive. 
- Halt immediately if proxy logs or packet captures show traffic leaving 127.0.0.1 or hitting external addresses
- Stop and reset if VirtualBox networking changes to Bridged or exposes port 3000 outside loopback
- Pause if CPU, RAM, or disk/SSD issues cause VM or host instability

Section 5: Lab Topology
Windows Host -> Oracle VirtualBox (NAT / NAT Network)
Kali Linux VM -> Docker Engine (bkimminich/juice-shop on 127.0.0.1:3000)

Section 6: Setup Evidence
Running container proof (sudo docker ps screenshot)
Live app proof (http://localhost:3000 screenshot)
Isolation proof (VirtualBox network adapter screenshot)

Section 7: Sign-Off
Name: Adeleke Mosimileoluwa
Declaration: Confirms all practice stays within the authorized local lab above

Date: 2026-12-21
Recovery Action: Stop all active tools, run `sudo docker restart juice-shop` (or recreate the container cleanly), verify isolation (`127.0.0.1:3000->3000/tcp`), and document the incident before resuming.
