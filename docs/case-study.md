# Case study: Hardening an Ubuntu VPS behind Cloudflare

Draft for the Fiverr portfolio (Linux server hardening and Cloudflare gigs). Every number comes from the tools' own output; see `docs/hardening-runbook.md` and `results/`.

## Title

Hardened Ubuntu 24.04 VPS + Cloudflare WAF: Lynis 58 → 67, SSL Labs A+, Security Headers A+

## Problem

A fresh Ubuntu 24.04 VPS (Hetzner) running a small public website. Out of the box it allowed root login over SSH, the firewall was off and nothing stopped brute-force login attempts. Its Lynis hardening index was 58. The goal: lock it down the way I would for a client, put it behind Cloudflare, and measure the result before and after.

## What I did

**Server**
- Created a sudo user and disabled root login and password login. SSH now accepts only keys and only that user, with 3 attempts per connection and forwarding turned off. Every change was tested in a second session before closing the first, so there was no risk of a lockout.
- UFW firewall: deny all incoming except SSH. Web ports 80 and 443 accept traffic **only from Cloudflare's IP ranges**, so nobody can bypass the WAF by hitting the server's IP directly.
- fail2ban bans any IP after 5 failed SSH logins, through UFW.
- Automatic daily security updates with unattended-upgrades, checked with a dry run.

**Website**
- The site runs in a Docker container bound to `127.0.0.1` only. I also demonstrated a common mistake: a container published the usual way (`-p 8081:80`) was **open to the internet even though UFW had no rule for it**, because Docker's firewall rules bypass UFW.
- Nginx in front as a reverse proxy, with HTTPS (TLS 1.2 and 1.3 only), HTTP/2 and six security headers: HSTS, Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Referrer-Policy and Permissions-Policy. Nginx version hidden.

**Cloudflare**
- Proxied DNS, SSL **Full (strict)** with a Cloudflare Origin Certificate, minimum TLS 1.2 at the edge.
- WAF custom rule blocking probes for `/wp-`, `/.env` and `/.git`.
- Rate limit: 30 requests per 10 seconds per IP.
- Nginx logs the real visitor IP from `CF-Connecting-IP`, trusted only from Cloudflare's ranges.

## Result

| | Before | After |
|---|---|---|
| Lynis hardening index | 58 | **67** |
| SSL Labs | B (first scan) | **A+** on all 4 Cloudflare IPs |
| Security headers | none set | securityheaders.com **A+**, all 6 headers |
| Open ports from outside | SSH | SSH only; 80/443 reachable only via Cloudflare |
| WAF | none | `/.env` → 403; rate limit → 429 after 37 requests |

- **fail2ban recorded 4,193 failed SSH logins and banned 82 IPs.** None could succeed, because password login is off. The first bot was banned 37 seconds after fail2ban started.
- On the day the WAF went live, Cloudflare's custom rule repeatedly blocked an outside IP from the US (not my tests), so those requests never reached the server.
- The first SSL Labs scan gave **B** because Cloudflare's edge still allowed TLS 1.0 and 1.1. Setting the minimum TLS version to 1.2 raised it to **A+**.
- While scanning, I found that some "open ports" in nmap (2323, 7512) were not on the server at all. I proved with a reserved test address and a hop-by-hop TTL test that the ISP's network was answering those ports itself. Lesson: always check a scan against what the server itself reports.

## Stack

Ubuntu 24.04, OpenSSH, UFW, fail2ban, unattended-upgrades, Docker, Nginx, Cloudflare (DNS, proxy, SSL Full strict, WAF, rate limiting), Lynis, nmap, SSL Labs, securityheaders.com

## Screenshots

In the repo (`screenshots/`):

| File | Shows |
|---|---|
| [`03-ssllabs-before-B.png`](../screenshots/03-ssllabs-before-B.png) | SSL Labs **B** on all 4 Cloudflare IPs, before the TLS 1.2 minimum |
| [`04-ssllabs-after-Aplus.png`](../screenshots/04-ssllabs-after-Aplus.png) | SSL Labs **A+** on all 4 Cloudflare IPs |
| [`05-securityheaders-Aplus.png`](../screenshots/05-securityheaders-Aplus.png) | securityheaders.com **A+**, all 6 headers |
| [`06-cloudflare-waf-events-bot-blocked.png`](../screenshots/06-cloudflare-waf-events-bot-blocked.png) | Cloudflare security events: an outside US IP blocked by the custom rule |
| [`07-cloudflare-waf-events-rate-limit.png`](../screenshots/07-cloudflare-waf-events-rate-limit.png) | Cloudflare security events: rate-limit and custom-rule blocks from my own tests (my IP hidden) |
| [`02-site-via-nginx-http-ip-hidden.png`](../screenshots/02-site-via-nginx-http-ip-hidden.png) | The site served by Nginx (step 3.4), server IP hidden |
| [`01-nginx-test-needs-sudo.png`](../screenshots/01-nginx-test-needs-sudo.png) | `nginx -t` failing without sudo, then passing with sudo |

Raw outputs in `results/after/`: [`lynis-after.txt`](../results/after/lynis-after.txt) (index 67), [`../before/lynis.txt`](../results/before/lynis.txt) (index 58, full report), [`nmap-after.txt`](../results/after/nmap-after.txt), [`ufw-status.txt`](../results/after/ufw-status.txt), [`fail2ban-status.txt`](../results/after/fail2ban-status.txt).

Best for Fiverr: 03 and 04 side by side, then 05 and 06, plus a cover image "Lynis 58 → 67 · SSL A+ · Headers A+".

The Cloudflare account email, account ID, server IP and home IP are hidden in every screenshot.

## Links

- Full runbook with every command: github.com/khan3575/server-security-lab
