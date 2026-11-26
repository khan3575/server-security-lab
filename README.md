# Server Security Lab

Hardening a fresh Ubuntu 24.04 VPS and putting it behind Cloudflare, measured before and after with Lynis, nmap, SSL Labs and securityheaders.com. Every number below comes straight from the tools' output in [`results/`](results/) and [`screenshots/`](screenshots/).

## Results

| Measure | Before | After |
|---|---|---|
| Lynis hardening index | 58 | **67** |
| SSL Labs | B (Cloudflare edge allowed TLS 1.0/1.1) | **A+** on all 4 Cloudflare IPs |
| securityheaders.com | no security headers | **A+**, all 6 headers |
| Ports reachable from the internet | SSH | SSH only; 80/443 accept Cloudflare only |
| SSH brute force | nothing stopping it | fail2ban: **4,193** failed logins seen, **82** IPs banned |
| Cloudflare WAF | none | `/.env` → **403**; rate limit → **429** after 37 requests |

| SSL Labs before | SSL Labs after |
|---|---|
| ![SSL Labs B](screenshots/03-ssllabs-before-B.png) | ![SSL Labs A+](screenshots/04-ssllabs-after-Aplus.png) |

![securityheaders.com A+](screenshots/05-securityheaders-Aplus.png)

## How a request travels

```
Visitor's browser
   │  https://lab.sakib-khan.com
   ▼
Cloudflare        DNS proxy · SSL Full (strict) · min TLS 1.2 · WAF rule · rate limit
   │  only Cloudflare IP ranges get through
   ▼
UFW firewall      deny incoming · 22 open · 80/443 from Cloudflare only
   │
   ▼
Ubuntu 24.04      SSH keys only · no root login · fail2ban · unattended-upgrades
   │
   ▼
Nginx             HTTPS (Cloudflare origin cert) · HTTP/2 · security headers · real visitor IP
   │  proxy_pass to 127.0.0.1:8080
   ▼
Docker            nginx:alpine serving one static page, bound to 127.0.0.1 only
```

## What was done

- **SSH:** sudo user, key-only login, root login off, `AllowUsers`, 3 attempts per connection, forwarding off. Every change tested in a second session first, so no lockout risk.
- **Firewall:** UFW deny-incoming; web ports accept only Cloudflare's IPv4 and IPv6 ranges, so the WAF can't be bypassed by hitting the server IP.
- **fail2ban:** 5 failed SSH logins in 10 minutes = 1 hour ban, enforced through UFW. The first real bot was banned 37 seconds after it started.
- **Automatic security updates** with unattended-upgrades.
- **Docker bound to 127.0.0.1**, plus a demo showing that a normally published container port is open to the internet even with no UFW rule, because Docker's firewall rules bypass UFW.
- **Nginx:** reverse proxy, HTTPS with TLS 1.2/1.3, HSTS, CSP, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, Permissions-Policy, version hidden.
- **Cloudflare:** proxied DNS, SSL Full (strict) with an origin certificate, minimum TLS 1.2, WAF rule blocking `/wp-`, `/.env` and `/.git`, rate limit of 30 requests per 10 seconds per IP.

## Read more

- [Case study](docs/case-study.md): problem, what was done, results
- [Runbook](docs/hardening-runbook.md): every step in order, with exact commands, why, and the output
- [Command reference](docs/commands.md): each command, where it runs, and what it does
- [Troubleshooting](docs/troubleshooting.md): 10 real problems hit during the lab, including an ISP intercepting nmap scans
- [Configs](configs/): SSH, fail2ban, Nginx and Docker files as used on the server
- [Screenshots](screenshots/): SSL Labs, securityheaders.com, Cloudflare security events

## Stack

Ubuntu 24.04 · OpenSSH · UFW · fail2ban · unattended-upgrades · Docker · Nginx · Cloudflare (DNS, proxy, SSL, WAF, rate limiting) · Lynis · nmap

The lab server was temporary. Its IP, private keys and the origin certificate are not in this repo.
