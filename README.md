![cbotrtx GitHub banner](banner.webp)

Building secure systems & automation. Aspiring Network Security Engineer: I build, break and verify security controls on my own Ubuntu machine, and I document the steps, the evidence and the bugs I hit.

## 5-Day Linux and Network Security Lab

One series, five projects, each with test scripts, before/after evidence and reboot verification.

| # | Project | What it covers | Key finding |
|---|---|---|---|
| 1 | [ubuntu-linux-security-hardening](https://github.com/cbotrtx/ubuntu-linux-security-hardening) | UFW, Fail2ban, auditd, sysctl, Lynis 61 to 66 | Sysctl drift after reboot caused by UFW and Apport |
| 2 | [nginx-secure-reverse-proxy-lab](https://github.com/cbotrtx/nginx-secure-reverse-proxy-lab) | TLS 1.2/1.3, catch-all, headers, rate limiting, admin auth | Unknown Host/SNI served by default site |
| 3 | [nginx-modsecurity-waf-lab](https://github.com/cbotrtx/nginx-modsecurity-waf-lab) | ModSecurity v3 + OWASP CRS, custom rules | Packaged CRS had no Log4Shell rule; audit log lost on rotation |
| 4 | [network-traffic-monitoring-lab](https://github.com/cbotrtx/network-traffic-monitoring-lab) | tshark, TLS key-log decryption, Python analyser | A passing TLS 1.1 test never tested the server |
| 5 | [intrusion-detection-auto-blocking](https://github.com/cbotrtx/intrusion-detection-auto-blocking) | Fail2ban on WAF detections, nftables bans, alerts | UFW-based bans never blocked loopback traffic |

## How I work

- Back up first, test config before reload, verify after reboot
- Prove enforcement from the attacker's side, not from the config
- Reconcile counts (wire vs logs, filter vs grep) to find blind spots
- Redact evidence and keep secrets out of git

## Tools

Linux (Ubuntu), NGINX, OpenSSL, ModSecurity, OWASP CRS, UFW, nftables, Fail2ban, auditd, AppArmor, Lynis, tcpdump, tshark/Wireshark, Python, Bash, Git
