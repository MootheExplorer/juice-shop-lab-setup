# juice-shop-lab-setup# Authorised Lab Rules of Engagement (RoE)

## 1. Target & Scope
- **In-Scope Target:** OWASP Juice Shop (Docker container: `bkimminich/juice-shop`)
- **In-Scope Address / Port:** `http://127.0.0.1:3000` (loopback-only inside Kali Linux VM)
- **Testing Machine:** Kali Linux VM on Oracle VirtualBox (NAT / NAT Network)
- **Out of Scope:** The Windows host OS, other virtual machines not listed above, local Wi-Fi/LAN devices, and any public/external websites or IP addresses.

## 2. Allowed Techniques
- Passive and active reconnaissance strictly against `127.0.0.1:3000`
- Manual web application testing (e.g., intercepting proxy via Burp Suite, browser dev tools)
- Automated vulnerability scanning throttled for local stability
- Testing for common OWASP Top 10 vulnerabilities (e.g., SQL injection, XSS, broken authentication, IDOR, security misconfigurations)

## 3. Exclusions & Restrictions
- No testing or scanning outside the `127.0.0.1:3000` target
- No Denial of Service (DoS) or stress/load testing against the host or container
- No attempts to escape the Docker container or pivot to the host OS / local network
- No real personal data, credentials, or third-party APIs used during testing

## 4. Stop Conditions & Recovery
Testing must pause or stop immediately if any of the following occur:
- **Unintended crash or instability:** The Juice Shop container, Docker daemon, or Kali VM becomes unresponsive.
- **Scope drift:** Any tool or request inadvertently targets an IP/domain outside `127.0.0.1:3000`.
- **Host impact:** Excessive CPU/RAM/disk usage affecting the Windows host machine.

**Recovery Action:** Stop all active tools, run `sudo docker restart juice-shop` (or recreate the container cleanly), verify isolation (`127.0.0.1:3000->3000/tcp`), and document the incident before resuming.
