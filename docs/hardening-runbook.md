# Lab runbook

Every step of the lab, in order: what was done, the exact commands, why, and the result.

Conventions:
- `LAB_IP` stands for the server's real IPv4 address, which is kept out of this public repo.
- Each heading says where the commands run: **Mac** (local machine), **lab server**, **Hetzner console** or **Cloudflare dashboard**.
- Always check the terminal prompt before running a command. The lab server prompt is `sakib@lab`.
- Problems and their fixes are listed in more detail in [`troubleshooting.md`](troubleshooting.md). A per-command reference is in [`commands.md`](commands.md).

## Status

| Step | Status |
|---|---|
| 1. Create the server and measure "before" | Done |
| 2. Harden the server (2.1 to 2.5) | Done |
| 3. Website in Docker behind Nginx (3.1 to 3.5) | Done |
| 4. Cloudflare (4.1 to 4.9) | Done |
| 5. Measure "after" (5.1 to 5.6) | Done |
| 5.7 Clean up: delete the server, DNS record, certificate and WAF rules | **Pending** |

**Before and after**

| Measure | Before | After |
|---|---|---|
| Lynis hardening index | 58 | **67** |
| Public ports (nmap from outside) | 22 open | 22 open; 80 and 443 filtered (Cloudflare only) |
| SSL Labs | first scan: B (Cloudflare allowed TLS 1.0/1.1) | **A+** on all 4 Cloudflare IPs |
| Security headers | none set (no web server yet) | securityheaders.com **A+**, all 6 headers |
| fail2ban (sshd) | not installed | 4,193 failed logins seen, 82 IPs banned |
| Cloudflare WAF | none | `/.env` blocked (403); rate limit returned 429 after 37 requests |

---

## Step 1: Create the server and measure "before"

### 1.0 Create an SSH key (local machine)
```
ssh-keygen -t ed25519 -f ~/.ssh/lab_key -C "lab-server-linux"
cat ~/.ssh/lab_key.pub
```
**Why:** a dedicated key for the lab keeps it separate from other servers, and it can be deleted with the lab. Ed25519 is short, fast and the current recommended key type. `-C` only sets a comment; the file name comes from `-f`.

Pasted the public key (`.pub`) into Hetzner when creating the server. The private key never leaves the local machine.

### 1.1 Create the server (Hetzner console)
- Type: CX23 (Cost-Optimized, x86, 2 vCPU, 4 GB RAM, 40 GB), €0.010/h
- Location: Helsinki
- Image: Ubuntu 24.04
- Networking: IPv4 + IPv6
- SSH key: `lab_key`
- Renamed the server in the console to `lab`

**Problem:** the form defaulted to Ubuntu 26.04, and once to a CCX13 dedicated plan (€43.42/month). **Fix:** selected the CX23 row and Ubuntu 24.04 by hand and checked the summary before creating.

### 1.2 First login (local machine)
```
ssh -i ~/.ssh/lab_key -o IdentitiesOnly=yes root@LAB_IP
```
**Why:** `-i` picks the key file. `IdentitiesOnly=yes` stops SSH from offering every other key in ssh-agent, which could use up the allowed login attempts.

**Problem:** first tried `-i ~/.ssh/lab_key_linux`, a file that does not exist. SSH fell back to the keys in ssh-agent and got in by luck. **Fix:** the file is `~/.ssh/lab_key`; `lab-server-linux` is only the key's comment. See `troubleshooting.md` #1.

### 1.3 Check the server (lab server, as root)
```
cat /root/.ssh/authorized_keys
cat /etc/os-release | head -3
hostnamectl set-hostname lab
exit
```
**Why:** confirm that only the expected key can log in and that the OS is the one ordered. The hostname `lab` shows in the prompt, which makes it hard to confuse this server with the production server `ubuntu-1`.

**Result:** one authorized key (matches `lab_key.pub`), Ubuntu 24.04.4 LTS, hostname set to `lab`.

### 1.4 Measure "before" (lab server, as root)
```
apt update
apt install -y lynis
lynis audit system --quick | tee /root/lynis-before.txt
ss -tulpn | tee /root/ports-before.txt
grep -i "hardening index" /root/lynis-before.txt
exit
```
**Why:** Lynis audits the system and gives a hardening score from 0 to 100, which is the main before/after number. `ss -tulpn` lists every listening TCP/UDP port and the process behind it, from the server's own point of view. `tee` shows the output and saves it to a file at the same time.

No `apt upgrade` was run, so the server was measured exactly as delivered. The login banner's offer to upgrade to 26.04 was ignored.

**Result:** **Hardening index 58**, 259 tests, 3 warnings, 46 suggestions. Only SSH (22) listens publicly (IPv4 and IPv6). DNS (53) listens on localhost only.

### 1.5 External scan (local machine, lab server only)
```
nmap -sV LAB_IP | tee results/before/nmap.txt
```
**Why:** shows what an attacker on the internet sees. `-sV` also detects the service and version behind each open port.

**Result:** 22/tcp open, OpenSSH 9.6p1. nmap also showed 53, 2323, 6969 and 7512, which do not exist on the server. These were proven to be ISP interception: see `troubleshooting.md` #3.

### 1.6 Copy the results off the server (local machine)
```
scp -i ~/.ssh/lab_key -o IdentitiesOnly=yes root@LAB_IP:/root/lynis-before.txt results/before/lynis.txt
scp -i ~/.ssh/lab_key -o IdentitiesOnly=yes root@LAB_IP:/root/ports-before.txt results/before/ports.txt
sed -i -E 's/\x1b\[[0-9;]*[A-Za-z]//g' results/before/lynis.txt
```
**Why:** the repo lives only on the local machine, never on the server, so results are copied down with `scp`. The `sed` command removes terminal colour codes from the Lynis output so the file is readable on GitHub.

Then replaced the server's IPv4, IPv6 and reverse-DNS name with `LAB_IP`, `LAB_IPV6` and `LAB_HOSTNAME`, and checked that no IP address was left:
```
grep -rE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' .
```
**Problem:** the Lynis file was first saved as `lynix.txt`, and `ports.txt` was not copied. See `troubleshooting.md` #2.

---

## Step 2: Harden the server

### 2.1 Create a sudo user (lab server, as root)
```
adduser sakib
usermod -aG sudo sakib
mkdir -p /home/sakib/.ssh
cp /root/.ssh/authorized_keys /home/sakib/.ssh/authorized_keys
chown -R sakib:sakib /home/sakib/.ssh
chmod 700 /home/sakib/.ssh
chmod 600 /home/sakib/.ssh/authorized_keys
```
**Why:** working as root means every typo runs with full power, and root is the first account bots try. A normal user with `sudo` must deliberately ask for admin rights, and every `sudo` use is logged. The key is copied so the new user can log in the same way. SSH refuses keys whose folder or file can be read by other users, hence `700` and `600`.

Tested in a second terminal, with the root session still open:
```
ssh -i ~/.ssh/lab_key -o IdentitiesOnly=yes sakib@LAB_IP
sudo whoami    # prints: root
```
**Result:** key login as `sakib` works, and so does `sudo`. The password is new and random, and used only on this server.

### 2.2 Lock down SSH (lab server, as sakib; root session kept open)
Wrote `/etc/ssh/sshd_config.d/00-hardening.conf` (copy in [`configs/ssh/00-hardening.conf`](../configs/ssh/00-hardening.conf)):
```
sudo tee /etc/ssh/sshd_config.d/00-hardening.conf > /dev/null <<'EOF'
... (see configs/ssh/00-hardening.conf)
EOF
sudo sshd -t
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|kbdinteractiveauthentication|allowusers|maxauthtries) '
sudo systemctl restart ssh
```
**Why each setting:**
- `PermitRootLogin no`: bots always try `root`, which needs no username guess.
- `PasswordAuthentication no`, `KbdInteractiveAuthentication no`: passwords can be guessed; keys practically cannot.
- `AllowUsers sakib`: any other account, including ones a package might create, cannot log in over SSH.
- `MaxAuthTries 3`, `LoginGraceTime 30`: fewer attempts per connection and less time to try them.
- `X11Forwarding`, `AllowAgentForwarding`, `AllowTcpForwarding no`: closes ways to tunnel through the server, which this lab does not need.
- `ClientAliveInterval 300`, `ClientAliveCountMax 2`: drops dead sessions after about 10 minutes.
- `LogLevel VERBOSE`: logs the key fingerprint used for each login.
- The file is named `00-...` so it loads first, because in sshd the first value set wins.

`sshd -t` checks the config for errors; restarting SSH with a broken config can lock you out. `sshd -T` prints the settings sshd will actually use, which confirms the file was picked up.

Tested in a new terminal before closing the root session:
```
ssh -i ~/.ssh/lab_key -o IdentitiesOnly=yes sakib@LAB_IP   # works
ssh -i ~/.ssh/lab_key -o IdentitiesOnly=yes root@LAB_IP    # Permission denied
```
**Result:** root login and password login are disabled. Only `sakib` with a key can log in. SSH stays on port 22.

### 2.2a Add access from a second computer (Hetzner console, then Mac)
The key was first set up on a Linux machine. To work from the Mac as well, the Mac's `lab_key.pub` had to be added. Password SSH is off, so this was done through the Hetzner web console, which works like a local screen and does not use SSH.

On the **Mac**, print the public key and copy the line:
```
ls ~/.ssh
cat ~/.ssh/lab_key.pub
```
In the **Hetzner console**, logged in as `sakib`:
```
echo 'PASTE_THE_PUBLIC_KEY_LINE_HERE' >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
cat ~/.ssh/authorized_keys      # two lines: the old key and the new one
```
**Why `>>`:** it appends a line. A single `>` would overwrite the file and remove the existing key.

First login from the **Mac**:
```
ssh -i ~/.ssh/lab_key sakib@LAB_IP
```
SSH asked to confirm the server's host key fingerprint. Before typing `yes`, the fingerprint was compared with the real one, read in the **Hetzner console**:
```
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```
**Why:** checking the fingerprint proves the Mac is talking to the real server and not to something in between (a man-in-the-middle). Both showed the same `SHA256:...` value, so the connection was accepted.

**Result:** the Mac can log in as `sakib` with its key. The console stayed open until this worked.

### 2.3 UFW firewall (lab server, as sakib)
```
sudo apt install -y ufw          # already installed (0.36.2-6)
grep IPV6 /etc/default/ufw       # IPV6=yes
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw show added              # 22/tcp listed before enabling
sudo ufw enable
sudo ufw status verbose
```
**Why:** "deny incoming" blocks every port that is not explicitly allowed, so a service started by mistake is not exposed. Only SSH (22), HTTP (80) and HTTPS (443) are needed. `IPV6=yes` makes the same rules apply to IPv6, which is otherwise an easy way around the firewall. `ufw show added` confirms 22 is allowed **before** `ufw enable`, so the firewall cannot cut off the SSH session.

**Result:** `Status: active`, default deny incoming / allow outgoing / disabled routed. 22, 80 and 443/tcp allowed on IPv4 and IPv6. Re-running the allow commands printed "Skipping adding existing rule".

### 2.4 fail2ban (lab server, as sakib)
```
sudo apt install -y fail2ban
sudo tee /etc/fail2ban/jail.local > /dev/null <<'EOF'
... (see configs/fail2ban/jail.local)
EOF
sudo systemctl enable --now fail2ban
sudo systemctl status fail2ban --no-pager | head -5
sudo fail2ban-client status sshd
```
**Why:** fail2ban watches the SSH log and bans any IP with 5 failed logins within 10 minutes, for 1 hour (copy in [`configs/fail2ban/jail.local`](../configs/fail2ban/jail.local)). `banaction = ufw` puts the ban into the UFW firewall, so all firewall rules live in one place. Settings go in `jail.local` because package updates overwrite `jail.conf`.

**Result:** `active (running)`. 37 seconds after it started, the sshd jail showed Total failed 7, Currently banned 1, Total banned 1: a real internet bot, banned through UFW. Later, `ufw status numbered` showed another bot banned (`REJECT IN ... # by Fail2Ban after 5 attempts against sshd`). The home IP is not whitelisted because the ISP uses CGNAT and the address changes, so no deliberate failed logins were made from the local machine.

### 2.5 Automatic security updates (lab server, as sakib)
```
sudo apt update && sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades     # chose "Yes"
cat /etc/apt/apt.conf.d/20auto-upgrades
sudo unattended-upgrade --dry-run --debug | tail -20
systemctl status apt-daily-upgrade.timer
```
**Why:** most break-ins use known bugs that already have a fix. unattended-upgrades installs security updates every day without anyone logging in.
- `dpkg-reconfigure -plow` turns the feature on and writes `20auto-upgrades`.
- In `20auto-upgrades`, both lines (`Update-Package-Lists` and `Unattended-Upgrade`) must end in `"1";`, which means "run daily".
- `--dry-run --debug` shows what would be installed, without changing anything.
- `apt-daily-upgrade.timer` is the systemd timer that runs the upgrade each day.

Automatic reboots were left off (the default), so a kernel update never restarts the server unexpectedly.

**Result:** the timer is `loaded ... enabled` and `active (waiting)`, with the next run scheduled for the following morning. The warning "some journal files were not opened" appeared only because `systemctl status` ran without `sudo`, and is harmless.

---

## Step 3: Website in Docker behind Nginx

Plan: the page runs in a Docker container that listens on `127.0.0.1:8080` only. Nginx on the host is the only public entry point and forwards requests to the container.

### 3.1 Install Docker (lab server)
```
sudo apt install -y docker.io docker-compose-v2
sudo systemctl enable --now docker
sudo docker --version && sudo docker compose version
```
**Why:** `docker.io` is Ubuntu's own Docker package, and `docker-compose-v2` adds the `docker compose` command, which starts the site from a file.

`sakib` was **not** added to the `docker` group. Anyone in that group can start a container that mounts the whole disk, which is the same as root without a password. Using `sudo docker` keeps every Docker action behind the sudo password and in the log.

### 3.2 Copy the site to the server (Mac, in the repo folder)
```
cd ~/Desktop/Projects/server-security-lab
ls configs/docker
scp -i ~/.ssh/lab_key -o IdentitiesOnly=yes -r configs/docker sakib@LAB_IP:~/lab-web
```
**Why:** the site files and `docker-compose.yml` live in the repo ([`configs/docker/`](../configs/docker/)). `scp -r` copies the whole folder to `~/lab-web` on the server.

**Problem:** the first attempts ran `scp` on the server (no `configs/docker` there) and with the destination cut off (scp printed its usage text). **Fix:** run it on the Mac, from the repo folder, as one line. See `troubleshooting.md` #4.

### 3.3 Start the site, local only (lab server)
```
cd ~/lab-web
sudo docker compose up -d
sudo docker ps
curl -sI http://127.0.0.1:8080 | head -1
sudo ss -tlnp | grep 8080
```
**Why:** `up -d` starts the container in the background. In `docker-compose.yml` the port is published as `127.0.0.1:8080:80`, so only the server itself can reach it; the site folder is mounted read-only (`:ro`). `curl` checks that the site answers, and `ss` checks which address the port is bound to.

Then on the **Mac**:
```
brew install nmap       # nmap was not installed on the Mac yet
nmap -p 8080 LAB_IP
```
**Result:**
- `docker ps`: `127.0.0.1:8080->80/tcp   lab-web`
- `curl`: `HTTP/1.1 200 OK`
- `ss`: `LISTEN ... 127.0.0.1:8080 ... docker-proxy`
- `nmap` from outside: `8080/tcp filtered`. The site is not reachable from the internet directly.

### 3.3a Demo: Docker bypasses UFW (lab server and Mac)
This shows **why** the container is bound to `127.0.0.1`. A test container was published on all addresses, with no UFW rule for its port.

On the **lab server**:
```
sudo docker run -d --name ufw-demo -p 8081:80 nginx:alpine
sudo docker ps                  # shows 0.0.0.0:8081->80/tcp, [::]:8081->80/tcp
sudo ufw status | grep 8081     # no output: UFW has no rule for 8081
```
While the container was running, on the **Mac**:
```
nmap -p 8081 LAB_IP             # 8081/tcp open
```
Then removed it on the **lab server**, and scanned again from the **Mac**:
```
sudo docker rm -f ufw-demo
nmap -p 8081 LAB_IP             # 8081/tcp filtered
```
**Why it happens:** Docker writes its own iptables rules for published ports, and those rules are checked before UFW's. So `-p 8081:80` opens the port to the whole internet even though UFW says "deny incoming". Binding to `127.0.0.1` (as in 3.3) avoids this, because the port never listens on a public address.

**Result:** 8081 was **open** while the container ran, despite no UFW rule, and **filtered** after it was removed.

**Problem:** some commands were first typed in the wrong terminal (Docker and UFW on the Mac), and once the word "then" was pasted into a command. See `troubleshooting.md` #4 and #5.

### 3.4 Nginx reverse proxy (lab server)
```
sudo apt install -y nginx
sudo nano /etc/nginx/sites-available/lab
```
First version of the site config:
```
server {
    listen 80;
    server_name _;
    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```
Enable it and remove the default site:
```
sudo ln -s /etc/nginx/sites-available/lab /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
```
**Why:** Nginx on the host is the single public entry point. It will handle HTTPS and security headers, and passes each request to the container on `127.0.0.1:8080`. `proxy_set_header` passes the original host name and client IP to the container. Ubuntu enables sites through a symlink from `sites-available` to `sites-enabled`. The default site is removed so it cannot answer instead of the lab site. `nginx -t` tests the config, and `&&` reloads only if the test passes, so a mistake never takes the site down.

**Problem:** `nginx -t` without `sudo` failed with `open() "/run/nginx.pid" failed (13: Permission denied)`. The config was fine; the test needs root. See `troubleshooting.md` #6.

**Result:** opening `http://LAB_IP` showed the lab page.

### 3.5 Security headers (lab server)
Added inside `server { ... }`, above `location`:
```
    server_tokens off;
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
    add_header Content-Security-Policy "default-src 'self'" always;
```
```
sudo nginx -t && sudo systemctl reload nginx
```
Checked from the **Mac**:
```
curl -sI http://LAB_IP
```
**Why each line:**
- `server_tokens off`: hides the Nginx version, so attackers cannot look up bugs for that exact version.
- `X-Frame-Options DENY`: the page cannot be loaded inside another site's frame (stops clickjacking).
- `X-Content-Type-Options nosniff`: the browser must trust the declared file type and not guess, which blocks some script-injection tricks.
- `Referrer-Policy strict-origin-when-cross-origin`: other sites see only the domain the visitor came from, not the full URL.
- `Permissions-Policy`: the page can never ask for the camera, microphone or location.
- `Content-Security-Policy default-src 'self'`: the browser loads scripts, styles and images only from this site, which blocks most cross-site scripting (XSS).
- `always`: send the headers on error pages too, not only on `200` responses.

HSTS was left for step 4, because it only makes sense once HTTPS works.

**Result:** `Server: nginx` (no version), and all five headers present: `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy`, `Permissions-Policy`, `Content-Security-Policy: default-src 'self'`.

---

## Step 4: Cloudflare and HTTPS

Order matters: Nginx must serve HTTPS **before** Cloudflare is switched to Full (strict), otherwise the site goes down in between. All Cloudflare changes are limited to the `lab` record; the `sakib-khan.com` and `api` records are never touched.

### 4.1 DNS record (Cloudflare dashboard)
**DNS → Records → Add record:** type `A`, name `lab`, content `LAB_IP`, proxy status **DNS only** (grey cloud).

**Why DNS only first:** while the origin certificate and Nginx HTTPS are being set up, `lab.sakib-khan.com` points straight at the server, so the setup can be tested directly.

### 4.2 Origin certificate (Cloudflare dashboard)
**SSL/TLS → Origin Server → Create Certificate**, with the defaults (RSA, 15 years) and hostname `lab.sakib-khan.com`.

**Why:** a Cloudflare Origin Certificate encrypts the connection between Cloudflare and the server, and Cloudflare can verify it, which Full (strict) requires. It is free and valid for 15 years. The private key is shown only once, so the page stayed open until 4.3 was done.

### 4.3 Save the certificate on the server (lab server)
```
sudo mkdir -p /etc/ssl/cloudflare
sudo nano /etc/ssl/cloudflare/lab.pem     # pasted the certificate
sudo nano /etc/ssl/cloudflare/lab.key     # pasted the private key
sudo chmod 600 /etc/ssl/cloudflare/lab.key
```
**Why:** `chmod 600` means only root can read the private key. The key and certificate are **never** committed: `.gitignore` blocks `*.key` and `*.pem`.

### 4.4 Nginx HTTPS (lab server)
Replaced `/etc/nginx/sites-available/lab` with the HTTPS version (copy in [`configs/nginx/lab`](../configs/nginx/lab)):
- A port-80 server block that only redirects to HTTPS (`return 301 https://$host$request_uri;`).
- A port-443 server block with `listen 443 ssl http2;` (IPv4 and IPv6), the origin certificate and key, `ssl_protocols TLSv1.2 TLSv1.3`, the security headers from 3.5, plus `Strict-Transport-Security "max-age=31536000"`, and the same `proxy_pass` to `127.0.0.1:8080` with `X-Forwarded-Proto https`.
```
sudo nginx -t && sudo systemctl reload nginx
```
**Why:**
- The `301` redirect sends every plain-HTTP visitor to HTTPS.
- TLS 1.2 and 1.3 only: older versions (TLS 1.0 and 1.1) have known weaknesses.
- HSTS (`Strict-Transport-Security`) tells browsers to use HTTPS only for this site for one year, which blocks downgrade attacks.
- HTTP/2 makes the page load faster.

**Problem:** `http2 on;` gave `unknown directive "http2"`. Ubuntu 24.04 ships Nginx 1.24, which only supports the older form `listen 443 ssl http2;`. A failed `nginx -t` does not reload, so the live site was not affected. See `troubleshooting.md` #7.

**Check:** opening `https://lab.sakib-khan.com` in the browser (still DNS only) showed `NET::ERR_CERT_AUTHORITY_INVALID`, with "CloudFlare Origin Certificate" as the certificate. This is expected: only Cloudflare trusts the origin certificate, not browsers. It proved that Nginx was serving HTTPS with the right certificate. Did not click "Proceed". See `troubleshooting.md` #8.

### 4.5 Turn on the Cloudflare proxy and Full (strict) (Cloudflare dashboard)
- **DNS:** switched the `lab` record to **Proxied** (orange cloud).
- **SSL/TLS → Overview:** set the encryption mode to **Full (strict)**.

**Why:** Proxied means visitors connect to Cloudflare, which hides the server's IP and puts Cloudflare's WAF and DDoS protection in front. Full (strict) means Cloudflare encrypts the connection to the server **and** checks that its certificate is valid, so the whole path is encrypted and verified.

### 4.6 Check HTTPS through Cloudflare (Mac)
```
dig +short lab.sakib-khan.com
curl -sI https://lab.sakib-khan.com
```
**Why:** `dig` shows which addresses the name resolves to; it should now be Cloudflare, not the server. `curl -sI` shows only the response headers.

**Result:** `dig` returned Cloudflare addresses (`172.67.x.x`, `104.21.x.x`), not `LAB_IP`. `curl` returned `HTTP/2 200` from `server: cloudflare`, with the HSTS header. The browser shows the padlock. Save these outputs in `results/` for the case study.

### 4.7 Allow web traffic only from Cloudflare (lab server, then Mac)
```
for ip in $(curl -s https://www.cloudflare.com/ips-v4) $(curl -s https://www.cloudflare.com/ips-v6); do
  sudo ufw allow proto tcp from $ip to any port 80,443 comment 'Cloudflare'
done
sudo ufw delete allow 80/tcp
sudo ufw delete allow 443/tcp
sudo ufw status numbered
```
**Why:** if ports 80 and 443 are open to everyone, an attacker who learns the server's IP can skip Cloudflare and its WAF entirely. The loop reads Cloudflare's official list of IPv4 and IPv6 ranges and allows 80 and 443 from those ranges only. The two `delete` commands remove the old "allow from anywhere" rules. SSH (22) stays open to all, protected by keys and fail2ban.

**Result:** 15 IPv4 and 7 IPv6 Cloudflare ranges added (rules tagged `# Cloudflare`), the generic 80/443 rules deleted, and `22/tcp ALLOW IN Anywhere` still in place.

Checked from the **Mac**:
```
curl -sI https://lab.sakib-khan.com | head -1     # HTTP/2 200
curl -m 5 -kI https://LAB_IP                       # times out
```
`-m 5` gives up after 5 seconds; `-k` skips the certificate check so the only thing tested is whether the port answers. The site works through Cloudflare, and a direct connection to the server's IP gets no answer.

### 4.8 Real visitor IPs in the Nginx logs (lab server)
```
{ for ip in $(curl -s https://www.cloudflare.com/ips-v4) $(curl -s https://www.cloudflare.com/ips-v6); do echo "set_real_ip_from $ip;"; done; echo "real_ip_header CF-Connecting-IP;"; } | sudo tee /etc/nginx/conf.d/cloudflare-realip.conf
sudo nginx -t && sudo systemctl reload nginx
sudo tail -3 /var/log/nginx/access.log
```
(copy in [`configs/nginx/cloudflare-realip.conf`](../configs/nginx/cloudflare-realip.conf))

**Why:** behind the proxy, every request comes from a Cloudflare IP, so logs and fail2ban would only ever see Cloudflare. Cloudflare sends the visitor's real IP in the `CF-Connecting-IP` header. `set_real_ip_from` tells Nginx to trust that header **only** when the request comes from a Cloudflare range, so nobody else can fake it.

**Result:** after a page load, the access log showed the visitor's real home IP (not a Cloudflare `172.x` or `162.x` address), with requests served over `HTTP/2.0`.

### 4.9 WAF rule and rate limit (Cloudflare dashboard, then Mac)
Both rules are scoped to the lab host only, so nothing changes for `sakib-khan.com` or `api.sakib-khan.com`. In the current dashboard the menu is **Application security → Security rules** (older guides call it **Security → WAF**).

1. Custom rule "Block bad paths", action **Block**:
   ```
   (http.host eq "lab.sakib-khan.com" and (http.request.uri.path contains "/wp-" or http.request.uri.path contains "/.env" or http.request.uri.path contains "/.git"))
   ```
   **Why:** bots constantly probe for WordPress logins, leaked `.env` files and exposed `.git` folders. This site has none of them, so any such request is hostile and is blocked at Cloudflare before it reaches the server.
2. Rate limiting rule "Lab rate limit": expression `(http.host eq "lab.sakib-khan.com")`, 30 requests per 10 seconds per IP, action **Block** for 10 seconds.
   **Why:** limits floods, scrapers and brute-force tools coming from a single IP.

Tested from the **Mac**:
```
curl -sI https://lab.sakib-khan.com/.env | head -1
for i in $(seq 1 40); do curl -s -o /dev/null -w "%{http_code} " https://lab.sakib-khan.com; done
```
`-o /dev/null` throws away the page and `-w "%{http_code} "` prints only the status code of each request.

**Result:** `/.env` returned **403**. In the 40-request loop, requests 1 to 37 returned `200` and the last 3 returned **429** (Too Many Requests). Both show up in Cloudflare's security events.

---

## Step 5: Measure "after"

Same tools and same home network as in step 1, so the numbers can be compared directly. Raw outputs go in `results/after/` and screenshots in `screenshots/`, with IPs hidden.

### 5.1 Lynis (lab server)
```
sudo lynis audit system --quick | tee ~/lynis-after.txt
grep -i "hardening index" ~/lynis-after.txt
```
**Why:** the same audit as in 1.4 gives the main before/after number.

**Result:** hardening index **58 → 67**.

Copy it off the server from the **Mac**, then remove colour codes and IPs as in 1.6:
```
scp -i ~/.ssh/lab_key -o IdentitiesOnly=yes sakib@LAB_IP:~/lynis-after.txt results/after/lynis.txt
```

### 5.2 External scan (Mac)
```
nmap -Pn -sV LAB_IP
nmap -Pn -p 22,80,443 LAB_IP
```
**Why `-Pn`:** the server no longer answers nmap's "is the host up" probes, so without `-Pn` nmap reported the host as down and stopped. `-Pn` skips that check and scans the ports anyway. See `troubleshooting.md` #9.

**Result:**
- 22/tcp **open** (SSH, key-only, fail2ban).
- 80/tcp and 443/tcp **filtered**: they answer only Cloudflare's ranges (step 4.7), not a direct scan.
- The only other port shown was `53/tcp tcpwrapped`, the same ISP interception as in the "before" scan (`troubleshooting.md` #3). Ports 2323 and 7512 did not appear this time.

### 5.3 fail2ban totals (lab server)
```
sudo fail2ban-client status sshd
```
**Result:** Total failed **4,193**, Total banned **82**, Currently banned 0. Every one of those attempts was a bot trying SSH; none could succeed, because password login is off (2.2).

### 5.4 securityheaders.com (browser)
Scanned `https://lab.sakib-khan.com` at securityheaders.com.

**Result:** **A+**, with all six headers present: Strict-Transport-Security, Content-Security-Policy, X-Frame-Options, X-Content-Type-Options, Referrer-Policy and Permissions-Policy.

### 5.5 SSL Labs (browser, then Cloudflare dashboard)
Scanned `lab.sakib-khan.com` at ssllabs.com/ssltest. It tests each of the 4 Cloudflare edge IPs (2 IPv4, 2 IPv6).

**First result:** **B** on all 4. Cloudflare's edge still accepted TLS 1.0 and 1.1, which SSL Labs caps at B. The server's own `ssl_protocols TLSv1.2 TLSv1.3` (4.4) did not help, because visitors' TLS ends at Cloudflare, not at Nginx. See `troubleshooting.md` #10.

**Fix (Cloudflare dashboard):** **SSL/TLS → Edge Certificates**:
- **Minimum TLS Version:** TLS 1.2
- **TLS 1.3:** On

**Result after re-scan:** **A+** on all 4 Cloudflare IPs.

### 5.6 Screenshots and raw outputs
Screenshots in `screenshots/` (account email, account ID, server IP and home IP hidden):
- `01-nginx-test-needs-sudo.png` (step 3.4)
- `02-site-via-nginx-http-ip-hidden.png` (step 3.4)
- `03-ssllabs-before-B.png` and `04-ssllabs-after-Aplus.png` (step 5.5)
- `05-securityheaders-Aplus.png` (step 5.4)
- `06-cloudflare-waf-events-bot-blocked.png` and `07-cloudflare-waf-events-rate-limit.png` (step 4.9)

Raw outputs in `results/after/` (server IP replaced with `LAB_IP`):
- `lynis-after.txt` (`hardening_index=67`; the before report is `results/before/lynis.txt`, index 58)
- `nmap-after.txt` (22 open, 80 and 443 filtered)
- `ufw-status.txt` (22 from anywhere, 80/443 from Cloudflare ranges only)
- `fail2ban-status.txt` (Total failed 4,193, Total banned 82)

### 5.7 Clean up — **PENDING**
When the case study is finished (from `CLAUDE.md`):
- **Hetzner:** delete the `lab` server and any snapshot. Billing stops on deletion.
- **Cloudflare:** delete the `lab` DNS record, revoke the origin certificate, delete or pause the WAF and rate-limit rules.
- Keep `~/.ssh/lab_key` for future labs.
- Run `grep -rE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' .` and review `git diff --staged` before the final commit.
