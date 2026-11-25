# Commands i used for this lab latter will be explained
## ssh key generation for the lab but inside my mac.

### ssh key generation
```
    ssh-keygen -t ed25519 -f ~/.ssh/lab_key -C "lab-server"
```
### ssh key copying
```
    cat ~/.ssh/lab_key.pub
```


### So you used the right key, but by luck. On a server that allowed only a few failed attempts, SSH trying several keys could also lock you out. That's why the clean command is better:
```
    ssh -i ~/.ssh/lab_key -o IdentitiesOnly=yes root@LAB_IP
```

added a new ssh key to the server and then procceded with 2.5
first installed unattended instller
then turned it on and checked its enabled status and time

Install it: sudo apt update && sudo apt install -y unattended-upgrades
Turn it on: sudo dpkg-reconfigure -plow unattended-upgrades and choose Yes.
Check it's enabled: cat /etc/apt/apt.conf.d/20auto-upgrades. Both lines should end in "1";.
Test it safely: sudo unattended-upgrade --dry-run --debug | tail -20
Check the timer: systemctl status apt-daily-upgrade.timer
