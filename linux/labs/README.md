# Linux Hands-on Labs

These labs are designed for a disposable Ubuntu, Debian, RHEL-compatible VM, or local container. Do not run destructive commands on production systems.

## Lab safety rules

- Prefer a throwaway VM or container.
- Read every command before running it.
- Keep a terminal with root access available when testing access controls.
- Record symptom, hypothesis, command, output, and conclusion.

## Lab 1: Explore the file system

**Goal:** Understand mounts, disk usage, inodes, and directory layout.

### Steps
```bash
pwd
findmnt
df -h
lsblk
stat /etc/passwd
sudo du -xh /var | sort -h | tail -20
```

### Debugging scenario
A server reports `No space left on device`, but the application team deleted a large log file and disk usage did not drop.

Investigate with:
```bash
df -h
sudo lsof +L1
sudo journalctl --disk-usage
```

### Expected learning
You should be able to explain why deleted files can still consume disk while a process holds an open file descriptor.

## Lab 2: Permissions and ownership

**Goal:** Debug file and directory access failures.

### Steps
```bash
sudo groupadd revision-deploy || true
sudo useradd -m -s /bin/bash revision-app || true
sudo mkdir -p /srv/revision
sudo chown root:revision-deploy /srv/revision
sudo chmod 2770 /srv/revision
sudo usermod -aG revision-deploy revision-app
namei -l /srv/revision
getent group revision-deploy
```

### Debugging scenario
Log in as a user that was just added to a group and cannot write to `/srv/revision`.

Investigate with:
```bash
id revision-app
sudo -iu revision-app id
namei -l /srv/revision
```

### Expected learning
You should be able to explain new login sessions, directory execute permission, and setgid inheritance.

## Lab 3: Processes and signals

**Goal:** Observe process state, parent-child relationships, and graceful termination.

### Steps
```bash
sleep 600 &
echo $!
ps -o pid,ppid,stat,cmd -p $!
lsof -p $!
kill -TERM $!
```

### Debugging scenario
A worker ignores graceful shutdown and deployment hangs.

Investigate with:
```bash
ps aux --sort=-%cpu | head
pstree -ap
journalctl -b -p warning
```

### Expected learning
You should know when to use SIGTERM, SIGHUP, and SIGKILL, and why collecting evidence before killing matters.

## Lab 4: Users and groups audit

**Goal:** Review local identities and privilege boundaries.

### Steps
```bash
getent passwd | head
getent group | head
sudo -l
last | head
```

### Debugging scenario
A deleted user left files behind and a new user unexpectedly sees numeric ownership.

Investigate with:
```bash
sudo find /home -nouser -o -nogroup
sudo find / -xdev -uid 1001 2>/dev/null | head
```

### Expected learning
You should understand UID/GID persistence independently of account names.

## Lab 5: Create and debug a systemd service

**Goal:** Build a minimal service and inspect logs.

### Steps
Create a script:
```bash
sudo tee /usr/local/bin/revision-heartbeat.sh >/dev/null <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail
while true; do
  echo "revision heartbeat $(date -Is)"
  sleep 10
done
SCRIPT
sudo chmod +x /usr/local/bin/revision-heartbeat.sh
```

Create a unit:
```bash
sudo tee /etc/systemd/system/revision-heartbeat.service >/dev/null <<'UNIT'
[Unit]
Description=Revision heartbeat demo
After=network.target

[Service]
Type=simple
ExecStart=/usr/local/bin/revision-heartbeat.sh
Restart=on-failure
User=nobody

[Install]
WantedBy=multi-user.target
UNIT
```

Run and inspect:
```bash
sudo systemctl daemon-reload
sudo systemctl start revision-heartbeat.service
systemctl status revision-heartbeat.service
journalctl -u revision-heartbeat.service -n 20
sudo systemctl stop revision-heartbeat.service
```

### Debugging scenario
Break `ExecStart` by changing the path, then run:
```bash
sudo systemctl daemon-reload
sudo systemctl restart revision-heartbeat.service
systemctl status revision-heartbeat.service
journalctl -u revision-heartbeat.service -b
systemd-analyze verify /etc/systemd/system/revision-heartbeat.service
```

### Expected learning
You should understand unit files, daemon reloads, status output, journald, and restart behavior.

## Lab 6: SSH client troubleshooting

**Goal:** Practice safe SSH diagnosis from the client side.

### Steps
```bash
ssh-keygen -t ed25519 -f /tmp/revision_ed25519 -N ""
chmod 600 /tmp/revision_ed25519
ssh -vvv user@example.invalid
```

### Debugging scenario
An engineer can connect from one laptop but not another.

Checklist:
- Is DNS resolving the same target?
- Is port 22 reachable?
- Is the correct key offered?
- Does the server trust the public key?
- Did host key verification fail after rebuild?

### Expected learning
You should be able to separate DNS, TCP, host-key, and user-authentication failures.

## Lab 7: Networking command drill

**Goal:** Diagnose connectivity layer by layer.

### Steps
```bash
ip addr
ip route
ss -tulpn
getent hosts example.com
dig example.com
curl -v https://example.com
```

### Debugging scenario
A service is healthy locally but unreachable from another host.

Investigate with:
```bash
ss -tulpn
ip route get 8.8.8.8
nc -vz localhost 80
curl -v http://127.0.0.1:80
```

### Expected learning
You should distinguish listener binding, routing, DNS, firewall, and application-layer failures.

## Lab 8: Shell scripting quality gate

**Goal:** Write production-safe Bash.

### Steps
Create `health-check.sh`:
```bash
cat > /tmp/health-check.sh <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail
url="${1:-https://example.com}"
code="$(curl -ksS -o /dev/null -w '%{http_code}' "$url")"
if [[ "$code" =~ ^[23] ]]; then
  echo "OK: $url returned $code"
else
  echo "FAIL: $url returned $code" >&2
  exit 1
fi
SCRIPT
bash -n /tmp/health-check.sh
bash /tmp/health-check.sh https://example.com
```

### Debugging scenario
Run with tracing:
```bash
bash -x /tmp/health-check.sh https://example.com
```

### Expected learning
You should understand strict mode, quoting, command substitution, and exit codes.

## Lab 9: Logs and incident timeline

**Goal:** Build a timeline from system logs.

### Steps
```bash
journalctl -b -p warning
journalctl --since "30 minutes ago"
journalctl -k --since today
sudo journalctl --disk-usage
```

### Debugging scenario
A service failed during boot.

Investigate with:
```bash
systemd-analyze critical-chain
journalctl -b -p err
journalctl -u SERVICE_NAME -b
```

### Expected learning
You should correlate service, kernel, and boot timing information.

## Lab 10: Cron with safe output and locking

**Goal:** Create a cron-friendly script that does not overlap.

### Steps
```bash
sudo tee /usr/local/bin/revision-cron-demo.sh >/dev/null <<'SCRIPT'
#!/usr/bin/env bash
set -euo pipefail
exec 9>/tmp/revision-cron-demo.lock
flock -n 9 || { echo "Another run is active"; exit 0; }
echo "cron demo $(date -Is)"
SCRIPT
sudo chmod +x /usr/local/bin/revision-cron-demo.sh
/usr/local/bin/revision-cron-demo.sh
```

Example crontab entry:
```cron
PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
*/5 * * * * /usr/local/bin/revision-cron-demo.sh >> /tmp/revision-cron-demo.log 2>&1
```

### Debugging scenario
A script works manually but fails in cron.

Investigate with:
```bash
crontab -l
systemctl status cron || systemctl status crond
journalctl -u cron --since today || journalctl -u crond --since today
cat /tmp/revision-cron-demo.log
```

### Expected learning
You should understand minimal cron environments, absolute paths, output capture, and overlap prevention.
