# Vulnerability Analysis (Lab 4)

**Name:** Ainsya Batrisya binti Abdullah  
**Student ID:** 52215125921

---

## Target Setup (Victims)

- **Target application:** VulnBank (https://vulnbank.org)
- **Target scope:** The web application layer running on ports 80 (HTTP) and 443 (HTTPS)

![Target nmap scan](images/target-nmap.png)

**Environment description:** An authorized online banking simulation web application used for web reconnaissance, asset discovery, and security assessment.

---

## Own Hosts (Attacker)

- **Attacker:** Kali Linux
- **Virtualization platform:** UTM
- **Network mode:** Shared Network with verified outbound internet and target reachability.
- **Toolchain used:**
  - Network & port scanning: Nmap
  - Directory enumeration: Gobuster
  - Browser & session analysis: Firefox Developer Tools

![Dashboard with Firefox Developer Tools](images/attacker-dashboard.png)

---

## Reconnaissance & Enumeration

### Port & Service Scanning

![Nmap scan of ports 80 and 443](images/recon-nmap.png)

This confirms that port 80 (HTTP) and port 443 (HTTPS) are open.

### Directory & Endpoint Discovery

![Gobuster directory scan](images/recon-gobuster.png)

The status codes show:

- **200:** the endpoint path exists and responds normally.
- **302:** `/merchant` redirects to `/merchant/login`.
- **405:** the endpoint rejected Gobuster's GET request because it expects a different HTTP method, such as POST for submitting a transfer.

---

## Findings & Evidence

### 1. Exposed Werkzeug interactive debugger (`/console`)

- **Severity:** High (Misconfiguration)
- **Endpoint:** https://vulnbank.org/console
- **Description:** The web application exposes the Python/Flask Werkzeug interactive debugging console directly in the production environment.

![Werkzeug console locked](images/finding-console.png)

Gobuster identified the `/console` endpoint, and browsing to it loaded the console interface, which displays a prompt requiring a server-side PIN.

### 2. Authenticated session & endpoint handling

- **Description:** Successfully registered and logged into a test user account as `ainsyab` (Acct 7561451780) to inspect application routing.
- **Evidence:** Verified via Firefox Developer Tools that the application manages user sessions and fetches dynamic dashboard parameters upon successful authentication.

![Authenticated dashboard](images/limitations-dashboard.png)

---

## Limitations & Interpretation (Analysis)

### Debug console limitations

The interactive console is publicly reachable, but it is protected by a PIN that is generated randomly and printed to the server's standard output. Without an additional vulnerability, direct Remote Code Execution is restricted. However, exposing debug panels in production violates security hardening standards.

![Console PIN prompt](images/limitations-console.png)

### CDN masking

The Cloudflare proxy headers seen during the Nmap scan and the content-signal responses on `/robots.txt` show how reverse proxies obscure origin server files, though application-level misconfigurations like debug routes may still remain exposed.

![Nmap showing Cloudflare proxy](images/cdn-nmap.png)
![robots.txt content signals](images/cdn-robots.png)

### Remediation recommendations

- Disable Flask debug mode in production environments to completely remove access to `/console`.
- Enforce strict perimeter access controls and review web server configuration headers.
