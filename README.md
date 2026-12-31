# Web Application VAPT (Sanitized)

Black-box, non-destructive security assessment of a web application. Published with permission; identifying details removed.

**Tools:** Nmap, Nikto, OWASP ZAP, Gobuster, sqlmap, testssl.sh, netcat

| Finding | Risk |
|---|---|
| PostgreSQL port exposed to the internet | Medium-High |
| CORS misconfiguration (scanner-flagged, unverified) | Medium |
| Private IP disclosed in HTTP header | Low-Medium |
| Missing security headers | Low-Medium |
| Possibly outdated nginx | Low |
| Admin login discoverable | Informational |

Full report: [VAPT_Report_Sanitized.pdf](VAPT_Report_Sanitized.pdf)
