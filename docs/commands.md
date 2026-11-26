# Command reference

Every command used in the lab so far, grouped by topic, with what it does and why it was used. For the full step-by-step log with results, see [`hardening-runbook.md`](hardening-runbook.md).

`LAB_IP` stands for the server's real IP address. **Where** says which terminal the command runs in: check the prompt first (`sakibkhan@...MacBook-Pro` is the Mac, `sakib@lab` is the lab server).

## SSH keys and login

| Command | Where | What it does and why |
|---|---|---|
| `ssh-keygen -t ed25519 -f ~/.ssh/lab_key -C "lab-server-linux"` | Local | Creates a new Ed25519 key pair just for the lab. `-f` sets the file name, `-C` is only a comment. |
| `ls ~/.ssh` | Local | Lists existing keys. Files ending in `.pub` are public keys; the files without `.pub` are private and never shared. |
| `cat ~/.ssh/lab_key.pub` | Local | Prints the public key so it can be pasted into Hetzner or `authorized_keys`. |
| `ssh -i ~/.ssh/lab_key -o IdentitiesOnly=yes sakib@LAB_IP` | Local | Logs in with exactly this key. `IdentitiesOnly=yes` stops SSH from trying every other key in ssh-agent. Without it, the login once worked "by luck" with a wrong `-i` path, and on a server with `MaxAuthTries 3` extra keys can use up the allowed attempts and lock you out. |
| `echo 'PUBLIC_KEY_LINE' >> ~/.ssh/authorized_keys` | Hetzner console | Adds a second computer's key. `>>` appends; `>` would erase the existing key. |
| `chmod 600 ~/.ssh/authorized_keys` | Server | Only the owner can read or write the file. SSH ignores it if others can. |
| `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` | Hetzner console | Prints the server's real host key fingerprint, to compare with the one SSH shows on the first connection. If they match, there is no man-in-the-middle. |
| `scp -i ~/.ssh/lab_key -o IdentitiesOnly=yes FILE sakib@LAB_IP:PATH` | Local | Copies files to or from the server over SSH. Add `-r` for a folder. Always run it on the local machine. |

## Measuring

| Command | Where | What it does and why |
|---|---|---|
| `lynis audit system --quick \| tee FILE` | Server | Security audit with a hardening score (0 to 100). The before/after score is the main result of the lab. |
| `ss -tulpn` | Server | Lists every listening TCP/UDP port and its process, as the server sees it. |
| `nmap -sV LAB_IP` | Local | Scans the server from outside, as an attacker would, and detects service versions. Scan only servers you own. |
| `nmap -p 8080 LAB_IP` | Local | Checks one port. `filtered` or `closed` means unreachable from outside. |
| `grep -rE '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+' .` | Local | Finds any IP address left in the repo before committing. |
| `sed -i -E 's/\x1b\[[0-9;]*[A-Za-z]//g' FILE` | Local | Removes terminal colour codes from saved output. |

## Users and SSH hardening

| Command | Where | What it does and why |
|---|---|---|
| `adduser sakib` / `usermod -aG sudo sakib` | Server (root) | Creates a normal user and gives it sudo, so day-to-day work is not done as root. |
| `sudo whoami` | Server | Prints `root` if sudo works. |
| `sudo sshd -t` | Server | Tests the SSH config. Always run before restarting SSH; a broken config can lock you out. |
| `sudo sshd -T \| grep ...` | Server | Shows the settings sshd will actually use, to confirm the hardening file is loaded. |
| `sudo systemctl restart ssh` | Server | Applies the new SSH settings. Keep the old session open and test in a second terminal first. |

## Firewall (UFW)

| Command | Where | What it does and why |
|---|---|---|
| `sudo ufw default deny incoming` / `allow outgoing` | Server | Blocks every incoming port unless allowed; the server can still reach out (updates, DNS). |
| `sudo ufw allow 22/tcp` | Server | Allows SSH. Must be done **before** `ufw enable`. |
| `sudo ufw show added` | Server | Lists the rules before enabling, to double-check 22 is there. |
| `sudo ufw enable` / `sudo ufw status verbose` | Server | Turns the firewall on and shows the active rules and defaults. |
| `sudo ufw allow proto tcp from RANGE to any port 80,443 comment 'Cloudflare'` | Server | Allows web traffic from one Cloudflare range. Run in a loop over Cloudflare's published list. |
| `sudo ufw delete allow 80/tcp` | Server | Removes the old "allow from anywhere" rule, so only Cloudflare can reach the web ports. |
| `sudo ufw status numbered` | Server | Shows rules with numbers; also shows IPs banned by fail2ban. |

## fail2ban

| Command | Where | What it does and why |
|---|---|---|
| `sudo systemctl enable --now fail2ban` | Server | Starts fail2ban now and at every boot. |
| `sudo fail2ban-client status sshd` | Server | Shows failed attempts and banned IPs for the SSH jail. |

## Automatic updates

| Command | Where | What it does and why |
|---|---|---|
| `sudo apt update && sudo apt install -y unattended-upgrades` | Server | Installs the automatic security update tool. |
| `sudo dpkg-reconfigure -plow unattended-upgrades` | Server | Turns it on (choose "Yes"). |
| `cat /etc/apt/apt.conf.d/20auto-upgrades` | Server | Confirms it is on: both lines must end in `"1";`. |
| `sudo unattended-upgrade --dry-run --debug \| tail -20` | Server | Shows what would be updated, without changing anything. |
| `systemctl status apt-daily-upgrade.timer` | Server | Confirms the daily timer is enabled and shows the next run. Use `sudo` to avoid the harmless journal warning. |

## Docker

| Command | Where | What it does and why |
|---|---|---|
| `sudo apt install -y docker.io docker-compose-v2` | Server | Installs Docker and the `docker compose` command. `sakib` is not added to the `docker` group, because that group is equal to root. |
| `sudo docker compose up -d` | Server (in `~/lab-web`) | Starts the site container in the background from `docker-compose.yml`. |
| `sudo docker ps` | Server | Lists running containers and their published ports. `127.0.0.1:8080->80` means local only; `0.0.0.0:8081->80` means open to the internet. |
| `curl -sI http://127.0.0.1:8080` | Server | Checks the container answers (`200 OK`) from inside the server. |
| `sudo docker run -d --name ufw-demo -p 8081:80 nginx:alpine` | Server | Demo only: publishes a container on all addresses to show Docker bypasses UFW. |
| `sudo docker rm -f ufw-demo` | Server | Stops and removes the demo container. |

## Nginx

| Command | Where | What it does and why |
|---|---|---|
| `sudo nano /etc/nginx/sites-available/lab` | Server | Edits the site config. |
| `sudo ln -s /etc/nginx/sites-available/lab /etc/nginx/sites-enabled/` | Server | Enables the site. |
| `sudo rm /etc/nginx/sites-enabled/default` | Server | Disables the default welcome site. |
| `sudo nginx -t && sudo systemctl reload nginx` | Server | Tests the config and reloads only if the test passes. Needs `sudo`. |
| `sudo tail -3 /var/log/nginx/access.log` | Server | Shows the last requests; used to confirm real visitor IPs appear. |
| `curl -sI http://LAB_IP` | Local | Shows response headers, to check the security headers and the hidden version. |

## TLS and Cloudflare

| Command | Where | What it does and why |
|---|---|---|
| `sudo chmod 600 /etc/ssl/cloudflare/lab.key` | Server | Only root can read the private key. |
| `dig +short lab.sakib-khan.com` | Local | Shows the IPs the domain resolves to. Cloudflare IPs mean the proxy is on. |
| `curl -sI https://lab.sakib-khan.com` | Local | Should show `HTTP/2 200`, `server: cloudflare` and the HSTS header. |
| `curl -m 5 -kI https://LAB_IP` | Local | Direct connection to the server. Should time out once only Cloudflare is allowed. |
