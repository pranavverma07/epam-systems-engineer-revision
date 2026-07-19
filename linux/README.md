# Linux Revision Guide

Linux is the foundation for most Cloud and DevOps platforms. Containers, Kubernetes nodes, CI runners, bastion hosts, virtual machines, load balancers, and observability agents all depend on Linux primitives: files, permissions, processes, users, networks, services, logs, and schedulers.

## Mental model

```mermaid
flowchart TD
    User[User or automation] --> Shell[Shell]
    Shell --> Kernel[Linux kernel]
    Kernel --> FS[File systems]
    Kernel --> Proc[Processes]
    Kernel --> Net[Network stack]
    Kernel --> Sec[Users, groups, permissions]
    Systemd[systemd] --> Proc
    Systemd --> Logs[journald and log files]
    Cron[cron] --> Shell
    SSH[sshd] --> User
```

## Table of contents

1. [File system](#file-system)
2. [Permissions](#permissions)
3. [Processes](#processes)
4. [Users](#users)
5. [Groups](#groups)
6. [Services](#services)
7. [SSH](#ssh)
8. [Networking commands](#networking-commands)
9. [Shell scripting](#shell-scripting)
10. [Systemd](#systemd)
11. [Logs](#logs)
12. [Cron](#cron)
13. [Hands-on labs](labs/README.md)

---

## File system

### Concept
The Linux file system is a single hierarchical tree starting at `/`. Devices, disks, pseudo-filesystems, application files, logs, and runtime state are mounted into this tree.

### Why it exists
A unified tree gives tools and applications one consistent way to access local disks, remote mounts, device metadata, and runtime kernel information.

### Internal working
- `/` is mounted first by the boot process.
- Other file systems are attached with `mount` according to `/etc/fstab`, systemd mount units, or runtime commands.
- Inodes store metadata such as owner, mode, timestamps, and block pointers.
- Directories map names to inode numbers.
- Pseudo-filesystems such as `/proc`, `/sys`, and `/dev` expose kernel and device state.

```mermaid
flowchart TD
    Root[/ /] --> Etc[/etc configuration]
    Root --> Var[/var changing data]
    Root --> Home[/home users]
    Root --> Proc[/proc kernel process view]
    Root --> Sys[/sys devices]
    Root --> Dev[/dev device nodes]
    Root --> Tmp[/tmp temporary files]
```

### Production examples
- `/var/log` grows until the root disk becomes full.
- A Kubernetes node uses `/var/lib/kubelet` and container runtime storage heavily.
- A missing `/etc/fstab` option can prevent an instance from booting.

### Commands
```bash
pwd
ls -lah
df -h
du -sh /var/log/*
find /var/log -type f -mtime +7
mount
findmnt
stat /etc/passwd
lsblk
```

### Common mistakes
- Deleting files without checking open file handles.
- Confusing disk usage from `du` with file system usage from `df`.
- Editing `/etc/fstab` without validating with `mount -a`.
- Storing application state in `/tmp` when it must survive reboot.

### Debugging
1. Check capacity: `df -h`.
2. Find large directories: `du -xh /var | sort -h | tail`.
3. Check deleted open files: `lsof +L1`.
4. Validate mounts: `findmnt` and `journalctl -b -p err`.

### Interview questions
- What is an inode?
- Why can `df` show full disk while `du` does not?
- What is the difference between `/proc` and `/sys`?
- How would you safely expand a full Linux disk?

---

## Permissions

### Concept
Linux permissions control which users and groups can read, write, or execute files and directories.

### Why it exists
Permissions isolate applications, protect secrets, and reduce blast radius when accounts or services are compromised.

### Internal working
Each file has an owner user, owner group, and mode bits for user, group, and others. Directories require execute permission to traverse. Special bits include setuid, setgid, and sticky bit.

```text
-rwxr-x---  user=app  group=deploy
 ^^^ ^^^ ^^^
  |   |   └── others
  |   └────── group
  └────────── owner
```

### Production examples
- SSH refuses private keys that are readable by other users.
- Web servers need read access to static assets but should not own deployment secrets.
- Shared release directories often use setgid so new files inherit the deployment group.

### Commands
```bash
ls -l
chmod 640 file
chmod u+x script.sh
chown app:deploy app.conf
umask
getfacl file
setfacl -m u:alice:r file
```

### Common mistakes
- Using `chmod 777` instead of understanding ownership.
- Forgetting execute permission on directories.
- Running services as `root` unnecessarily.
- Applying recursive `chown` or `chmod` to `/`, `/etc`, or `/var` accidentally.

### Debugging
1. Confirm identity: `id`.
2. Inspect each path component: `namei -l /path/to/file`.
3. Check ACLs: `getfacl /path/to/file`.
4. Check service user: `systemctl cat service-name`.

### Interview questions
- Why does a directory need execute permission?
- Explain setuid, setgid, and sticky bit.
- What is `umask`?
- How would you debug `Permission denied` for a service?

---

## Processes

### Concept
A process is a running instance of a program with its own PID, memory, file descriptors, environment, state, and parent process.

### Why it exists
Processes allow Linux to run many isolated workloads concurrently while the kernel schedules CPU, memory, and I/O.

### Internal working
- `fork()` creates a child process.
- `exec()` replaces the current process image with a new program.
- The scheduler assigns CPU time.
- Signals request process actions such as terminate, reload, or stop.
- Exit codes communicate success or failure to parents.

### Production examples
- A web service leaks file descriptors and stops accepting connections.
- A zombie process appears when the parent does not reap child exit status.
- High CPU from one process affects co-located workloads.

### Commands
```bash
ps aux
pstree -ap
top
pidstat 1
pgrep nginx
kill -TERM <pid>
kill -HUP <pid>
lsof -p <pid>
cat /proc/<pid>/status
```

### Common mistakes
- Using `kill -9` before graceful termination.
- Ignoring parent-child relationships.
- Restarting a service without collecting evidence.
- Assuming high load average always means high CPU.

### Debugging
1. Identify offenders: `top`, `ps -eo pid,ppid,stat,cmd,%cpu,%mem --sort=-%cpu`.
2. Inspect files and sockets: `lsof -p PID`.
3. Check waits: `ps -eo state,pid,cmd | grep '^D'`.
4. Review service logs before restart.

### Interview questions
- What is the difference between process and thread?
- What is a zombie process?
- What does load average mean?
- What is the difference between SIGTERM and SIGKILL?

---

## Users

### Concept
Users are identities used by humans and services. Linux authorizes actions based on user IDs, group IDs, capabilities, and policy.

### Why it exists
Separate users make accountability, isolation, least privilege, and auditability possible.

### Internal working
- `/etc/passwd` stores account metadata.
- `/etc/shadow` stores password hashes and aging data.
- UID `0` is root.
- Service accounts usually have no interactive shell.
- `sudo` grants controlled privilege escalation.

### Production examples
- CI deploys through a restricted `deploy` user.
- Applications run as non-root service accounts.
- Break-glass admin accounts are audited and rarely used.

### Commands
```bash
id
whoami
getent passwd app
sudo -l
useradd --system --shell /usr/sbin/nologin app
passwd -l app
last
```

### Common mistakes
- Sharing one account between engineers.
- Giving passwordless sudo broadly.
- Running application processes as root.
- Deleting users before checking file ownership and running processes.

### Debugging
1. Confirm the effective user: `id`.
2. Check sudo policy: `sudo -l`.
3. Review login history: `last`, `lastlog`.
4. Find files owned by a UID: `find / -uid UID -xdev`.

### Interview questions
- What files define local Linux users?
- Why should services avoid running as root?
- What is the difference between `su` and `sudo`?
- How do you lock an account without deleting it?

---

## Groups

### Concept
Groups collect users so permissions can be assigned to teams or services instead of individual accounts.

### Why it exists
Groups simplify access control, enable shared operations, and support least privilege at scale.

### Internal working
- `/etc/group` maps group names to GIDs and members.
- A process has a primary group and supplementary groups.
- Group changes usually require a new login session to take effect.

### Production examples
- `docker` group allows Docker socket access and effectively root-level control.
- `deploy` group owns release directories.
- `adm` or distribution-specific groups grant log-reading access.

### Commands
```bash
groups
id alice
getent group deploy
groupadd deploy
usermod -aG deploy alice
newgrp deploy
chgrp deploy /srv/app
```

### Common mistakes
- Forgetting `-a` with `usermod -G`, which removes existing supplementary groups.
- Adding users to powerful groups without risk review.
- Expecting group membership changes in an existing session.

### Debugging
1. Check `id username`.
2. Re-login or use `newgrp` after changes.
3. Inspect group ownership with `namei -l`.
4. Review sensitive group membership regularly.

### Interview questions
- What is a primary group?
- Why is membership in the `docker` group sensitive?
- How do group permissions interact with ACLs?
- Why might a user still lack access after being added to a group?

---

## Services

### Concept
A service is a long-running background workload managed by the operating system, usually through systemd on modern distributions.

### Why it exists
Services need reliable start, stop, restart, dependency ordering, logging, isolation, and automatic recovery.

### Internal working
Service managers start processes from unit definitions, track main PIDs or cgroups, capture output, enforce dependencies, and apply restart policies.

### Production examples
- `nginx` starts after networking is available.
- An application restarts on failure but not on clean exit.
- A database has stricter resource and restart policies than a stateless API.

### Commands
```bash
systemctl status nginx
systemctl start nginx
systemctl stop nginx
systemctl restart nginx
systemctl reload nginx
systemctl enable nginx
systemctl is-enabled nginx
```

### Common mistakes
- Editing vendor unit files directly instead of using drop-ins.
- Restarting when reload would be safer.
- Enabling a service without confirming startup dependencies.
- Ignoring failed restart loops.

### Debugging
1. `systemctl status service`.
2. `journalctl -u service -b`.
3. `systemctl cat service`.
4. `systemd-analyze verify unit-file`.

### Interview questions
- What is the difference between restart and reload?
- How does a service manager improve reliability?
- What is a failed service restart loop?
- How do you override a systemd unit safely?

---

## SSH

### Concept
SSH provides encrypted remote login, command execution, tunneling, and file transfer.

### Why it exists
Administrators and automation need secure remote access over untrusted networks.

### Internal working
SSH negotiates encryption, authenticates the server host key, authenticates the user, then opens one or more channels for shells, commands, or forwarding.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: TCP connect to port 22
    S->>C: Server host key
    C->>S: Key exchange and cipher negotiation
    C->>S: User authentication
    S->>C: Session channel
```

### Production examples
- Bastion hosts restrict administrative entry points.
- CI systems deploy with short-lived SSH certificates or restricted keys.
- Port forwarding is used for emergency database access through a jump host.

### Commands
```bash
ssh user@host
ssh -i key.pem user@host
ssh -J bastion user@private-host
ssh -L 15432:db:5432 user@bastion
scp file user@host:/tmp/
sftp user@host
ssh-keygen -t ed25519
```

### Common mistakes
- Disabling host key checking in automation.
- Using shared private keys.
- Leaving password login enabled on internet-facing hosts.
- Setting private key permissions too open.

### Debugging
1. Use verbose mode: `ssh -vvv user@host`.
2. Check server logs: `journalctl -u ssh` or `journalctl -u sshd`.
3. Verify key permissions: `chmod 600 ~/.ssh/id_ed25519`.
4. Confirm firewall and route to port 22.

### Interview questions
- What problem do SSH host keys solve?
- Why are private key permissions enforced?
- What is a bastion host?
- How does SSH local port forwarding work?

---

## Networking commands

### Concept
Linux networking commands inspect and modify interfaces, addresses, routes, DNS, sockets, and packet flow.

### Why it exists
Cloud systems fail through DNS errors, firewall rules, route problems, port conflicts, MTU issues, and application listener mistakes.

### Internal working
Packets pass through interfaces, routing tables, neighbor discovery or ARP, firewall hooks, sockets, and application processes.

### Production examples
- A service listens on `127.0.0.1` instead of `0.0.0.0`.
- DNS resolves differently inside a container.
- A security group allows traffic, but the host firewall blocks it.

### Commands
```bash
ip addr
ip route
ss -tulpn
ping -c 4 host
traceroute host
curl -v http://host:port
nc -vz host port
dig example.com
resolvectl status
tcpdump -i eth0 port 443
```

### Common mistakes
- Using deprecated `ifconfig` and `netstat` without knowing modern equivalents.
- Testing only ICMP when the application uses TCP or UDP.
- Ignoring DNS caching and split-horizon DNS.
- Running packet captures without limiting scope.

### Debugging
1. Resolve name: `dig name`.
2. Check route: `ip route get IP`.
3. Check listener: `ss -tulpn`.
4. Test TCP: `nc -vz host port`.
5. Capture packets only if needed: `tcpdump -nn -i IFACE host IP and port PORT`.

### Interview questions
- How do you check which process owns a port?
- What is the difference between DNS failure and TCP failure?
- How do routing tables decide next hop?
- Why might ping work while HTTPS fails?

---

## Shell scripting

### Concept
Shell scripting automates command-line workflows using variables, conditions, loops, functions, pipelines, and exit codes.

### Why it exists
Operations teams need repeatable automation for checks, deployment glue, backups, reporting, and incident response.

### Internal working
The shell parses input, expands variables and globs, connects processes with pipes, redirects file descriptors, and returns exit statuses.

### Production examples
- Health-check scripts run from CI.
- Backup scripts validate prerequisites before copying data.
- Incident scripts collect diagnostics without changing state.

### Commands and patterns
```bash
#!/usr/bin/env bash
set -euo pipefail

log() { printf '[%s] %s\n' "$(date -Is)" "$*"; }

if systemctl is-active --quiet nginx; then
  log "nginx is running"
else
  log "nginx is not running"
  exit 1
fi
```

### Common mistakes
- Not quoting variables.
- Ignoring exit codes.
- Parsing human-formatted output when a machine-readable option exists.
- Running destructive commands without dry-run or confirmation controls.

### Debugging
1. Syntax check: `bash -n script.sh`.
2. Trace execution: `bash -x script.sh`.
3. Print variables safely with context.
4. Use `shellcheck` when available.

### Interview questions
- What does `set -euo pipefail` do?
- Why should variables be quoted?
- How do exit codes affect CI pipelines?
- What is the difference between single and double quotes?

---

## Systemd

### Concept
systemd is the init system and service manager used by many Linux distributions. It starts the system, manages units, tracks processes with cgroups, and integrates logging, timers, sockets, mounts, and dependencies.

### Why it exists
Modern systems need parallel startup, dependency management, supervision, standardized logs, resource control, and predictable service behavior.

### Internal working
- PID 1 starts units based on targets.
- Unit files describe desired state.
- Dependencies such as `After=` and `Requires=` control ordering and requirement relationships.
- cgroups let systemd track all processes belonging to a service.
- Drop-ins override vendor units without editing packaged files.

```mermaid
flowchart LR
    Boot --> PID1[systemd PID 1]
    PID1 --> Target[multi-user.target]
    Target --> Network[network-online.target]
    Target --> App[app.service]
    App --> CGroup[service cgroup]
    App --> Journal[journald]
```

### Production examples
- Add `Restart=on-failure` for a stateless worker.
- Use `EnvironmentFile=` for non-secret configuration.
- Use `systemctl edit app.service` for local overrides.
- Use timers instead of cron when you need dependency tracking and journal integration.

### Commands
```bash
systemctl list-units --type=service
systemctl status app.service
systemctl cat app.service
systemctl edit app.service
systemctl daemon-reload
systemctl reset-failed
systemd-analyze blame
systemd-analyze critical-chain
```

### Common mistakes
- Confusing `After=` with `Requires=`.
- Forgetting `systemctl daemon-reload` after changing unit files.
- Putting secrets directly in unit files.
- Using `Restart=always` for jobs that should fail visibly.

### Debugging
1. Validate unit syntax: `systemd-analyze verify app.service`.
2. Check final merged unit: `systemctl cat app.service`.
3. Inspect logs: `journalctl -u app.service -b`.
4. Review dependency chain: `systemctl list-dependencies app.service`.

### Interview questions
- Why is PID 1 special?
- Difference between `After=` and `Requires=`?
- What is a systemd target?
- Why are cgroups useful for service management?

---

## Logs

### Concept
Logs are timestamped records of system, service, security, and application events.

### Why it exists
Logs provide evidence for debugging, auditing, capacity analysis, security investigations, and post-incident learning.

### Internal working
Linux systems commonly use journald for structured service logs and files under `/var/log` for syslog, application, package, audit, and rotation-managed logs. Logrotate compresses and rotates files to prevent unbounded growth.

### Production examples
- `journalctl -u api -S -1h` identifies a deployment regression.
- `/var/log/auth.log` or `/var/log/secure` shows failed SSH attempts.
- Log rotation prevents `/var` from filling.

### Commands
```bash
journalctl -b
journalctl -u nginx -f
journalctl -p err..alert
journalctl --since "1 hour ago"
tail -f /var/log/syslog
less /var/log/auth.log
logrotate -d /etc/logrotate.conf
```

### Common mistakes
- Looking only at application logs and ignoring kernel or system logs.
- Not correlating timestamps across time zones.
- Deleting active log files instead of rotating or truncating safely.
- Not preserving logs before restarting failed services.

### Debugging
1. Define incident time window.
2. Check service logs with `journalctl -u service --since ...`.
3. Check kernel errors with `journalctl -k`.
4. Check auth and sudo events.
5. Correlate with deployments and infrastructure changes.

### Interview questions
- What is the difference between journald and syslog?
- How do you follow logs for one service?
- How do you investigate disk full caused by logs?
- Why is timestamp consistency important?

---

## Cron

### Concept
Cron schedules recurring commands at specified times.

### Why it exists
Systems need repeated maintenance tasks such as cleanup, reports, renewals, sync jobs, and checks.

### Internal working
Cron daemons read user crontabs and system cron files, match entries against current time, then run commands with a minimal environment. Output is mailed or logged depending on configuration.

### Production examples
- Nightly backup verification.
- Certificate renewal checks.
- Temporary file cleanup.
- Legacy batch processing where systemd timers are not available.

### Commands
```bash
crontab -l
crontab -e
sudo crontab -u app -l
systemctl status cron
systemctl status crond
journalctl -u cron
journalctl -u crond
```

Example entry:

```cron
# Run every 15 minutes
*/15 * * * * /usr/local/bin/health-check.sh >> /var/log/health-check.log 2>&1
```

### Common mistakes
- Assuming interactive shell environment variables exist.
- Using relative paths.
- Not redirecting output.
- Creating overlapping jobs.
- Forgetting time zone and daylight saving behavior.

### Debugging
1. Use absolute paths for commands and files.
2. Add explicit `PATH` and required variables.
3. Redirect stdout and stderr.
4. Check cron service logs.
5. Use lock files or `flock` to prevent overlap.

### Interview questions
- Why does a script work manually but fail in cron?
- How do you prevent overlapping cron jobs?
- What are systemd timers, and when might they be better?
- How do you capture cron output?
