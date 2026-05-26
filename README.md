# Lab: What Is the `/var` Directory?

- **Series:** linux-ops-mastery — Linux Filesystem Hierarchy Standard
- **Subjects covered:** Purpose of `/var` under FHS 3.0, variable data that changes during normal operation, `/var/log/` (system logs — `messages`, `secure`, `audit/audit.log`), `/var/lib/` (persistent service state — `rpm`, `dnf`, `systemd`, databases), `/var/cache/` (regeneratable cache), `/var/spool/` (queued work — `cron`, `mail`, `at`), `du` for top consumers, log rotation status with `logrotate -d`
- **Career arcs covered:** RHCSA (`journalctl`, log troubleshooting, disk-full incidents), RHCE (Ansible playbook logs land here; service state reads here), SRE (the directory you live in during incidents), DevOps (container vs VM persistence pivots around `/var`), AI/MLOps (training logs and model checkpoints if poorly placed end up here)
- **Prerequisite:** Basic `ls`, `cd`, `cat`, `sudo`, `du`, `df` on RHEL 9 / Rocky 9 / Ubuntu
- **Time Estimate:** 20 to 35 minutes
- **Difficulty arc:** Task 1 inspect · 2–3 inventory + read · 4–5 demonstrate purpose · 6 capstone audit

---

## Objective

Move from "logs go somewhere under `/var`" to a structural understanding of **why** `/var` is its own hierarchy and **what** each major subtree is for. By the end of this lab you can enumerate the top of `/var`, identify the canonical RHEL 9 log files in `/var/log/` (`messages`, `secure`, `audit/audit.log`), read the persistent-state shape of `/var/lib/` (RPM, DNF, systemd, database engines), distinguish cache from spool from log, find the biggest consumer with `du`, and dry-run `logrotate` to see whether daily compression is keeping up.

You will also internalize **the disk-full triage flow**: when `/var` fills up, no service can write its state and the host descends into "everything is broken" quickly. Knowing the layout means knowing exactly where to look.

*The capstone is the audit prompt: walk every major `/var` subtree, identify the top disk consumer in each, and produce a logrotate dry-run report showing the next scheduled rotation.*

---

## Concept: Why `/var` Exists

`/var` exists because **`/usr` was designed to be mountable read-only**. Once `/usr` is read-only, any data the system **writes** during operation — logs, mail queues, package databases, daemon state, caches — needs a separate home. That home is `/var`.

```
   ┌────────────────────────────────────────────────────────────┐
   │  /usr   ← STATIC, potentially read-only shareable programs  │
   │  /etc   ← STATIC, host-specific configuration               │
   ├────────────────────────────────────────────────────────────┤
   │  /var   ← VARIABLE data written by running services         │
   │     ├── log/    (rolling system & service logs)             │
   │     ├── lib/    (persistent service state — rpm, dnf, ...)  │
   │     ├── cache/  (regeneratable expensive computation)       │
   │     ├── spool/  (queued work — cron, at, mail)              │
   │     ├── tmp/    (preserved-across-reboot scratch)           │
   │     └── run/    (symlink → /run on modern RHEL)             │
   └────────────────────────────────────────────────────────────┘

   FHS rule: anything a daemon writes while running goes in /var.
   FHS rule: anything that survives reboot but is regeneratable: /var/cache
   FHS rule: anything that survives reboot AND is NOT regeneratable: /var/lib
```

> **Why this matters:** When a host runs out of disk, it is almost always `/var` that fills first. RHCSA, RHCE, SRE — every job role hits this on day one. Knowing the layout is half the fix.

---

## 📜 Why `/var` Exists — The Story

In the early days of multi-user Unix at Bell Labs and Berkeley, programs and their state lived in the same place. As workstations and time-sharing systems grew, two pressures collided: **storage was expensive** and **`/usr` got large**. The solution at Berkeley was to make `/usr` **shareable** — multiple identical workstations could mount a single read-only `/usr` from a server over NFS. To do that, anything the local machine **wrote** had to move out of `/usr`.

The result was `/var` — "variable" — defined in the late 1980s and codified by the FHS in 1994. The standard said `/usr` could be read-only and shareable across hosts; `/var` was host-specific and writable. Each subtree got a clear job: `/var/log` for rolling logs, `/var/spool` for queued work like email and cron, `/var/lib` for state daemons must keep between restarts, `/var/cache` for expensive computation that could be thrown away.

FHS 2.0 (1995) refined this further: `/var/run` was added for **runtime PIDs and sockets**, `/var/lock` for cooperative file locks. Then systemd came along in the 2010s and moved both into `/run` (a `tmpfs` mounted at boot), with `/var/run` becoming a symlink to `/run` for backward compatibility. On RHEL 9 today you can still write `/var/run/sshd.pid` and it will be silently redirected to `/run/sshd.pid`.

Modern services follow the same conventions. `dnf` keeps its database in `/var/lib/dnf/`. `systemd-journald` writes to `/var/log/journal/`. Postfix queues mail in `/var/spool/postfix/`. Web servers log to `/var/log/nginx/` or `/var/log/httpd/`. The pattern is universal because the FHS made it so.

> **The point of the story:** `/var` is where the **running system writes its memory**. Logs, queues, databases, caches — all the things that distinguish a host that has been alive for six months from one freshly installed.

---

## 👪 The `/var` Family — Who Lives There

### The five subtrees you must know

| Subtree | Role | Survives reboot? | Regeneratable? |
|---|---|---|---|
| `/var/log/` | Service and system logs | Yes | Yes (if you do not need history) |
| `/var/lib/` | Persistent service state (RPM db, DNF db, systemd state) | Yes | **No** — losing it loses installation history |
| `/var/cache/` | Pre-computed expensive data | Yes | **Yes** — by definition |
| `/var/spool/` | Queued work waiting to be processed | Yes (must) | **No** — losing it loses queued jobs |
| `/var/tmp/` | Scratch space that survives reboot (unlike `/tmp`) | Yes | Yes |

### Canonical files under `/var/log` on RHEL 9

| File | Role | Reader of choice |
|---|---|---|
| `/var/log/messages` | General system log via rsyslog | `tail`, `grep` |
| `/var/log/secure` | Authentication + sudo + sshd messages | `tail`, `grep` |
| `/var/log/audit/audit.log` | Linux Audit subsystem events | `ausearch`, `aureport` |
| `/var/log/cron` | Cron daemon dispatch and command output | `grep` |
| `/var/log/maillog` | Mail server (postfix/sendmail) | `grep` |
| `/var/log/boot.log` | Boot service status (plymouth-recorded) | `cat` |
| `/var/log/dnf.log`, `dnf.rpm.log` | DNF transaction history | `grep` |
| `/var/log/journal/` | systemd-journald binary journal | `journalctl` |

### Canonical contents of `/var/lib` on RHEL 9

| Path | Owner package | Contents |
|---|---|---|
| `/var/lib/rpm/` | `rpm` | RPM database — every installed package's metadata |
| `/var/lib/dnf/` | `dnf` | DNF history, modulemd, repo cache pointers |
| `/var/lib/systemd/` | `systemd` | First-boot, random-seed, coredump pointers |
| `/var/lib/NetworkManager/` | `NetworkManager` | DHCP leases, internal state |
| `/var/lib/selinux/` | `policycoreutils` | Policy store snapshots |
| `/var/lib/postgresql/` (when installed) | `postgresql-server` | The actual database cluster |
| `/var/lib/mysql/` (when installed) | `mysql-server` or `mariadb-server` | Database files |
| `/var/lib/docker/` or `/var/lib/containers/` | `docker`/`podman` | Image and container layers |

### Spool destinations

| Path | Queue | Cleared by |
|---|---|---|
| `/var/spool/cron/` | Per-user crontabs | `crontab -e` |
| `/var/spool/anacron/` | Anacron timestamps | anacron itself |
| `/var/spool/at/` | `at` and `batch` queued jobs | `atd` |
| `/var/spool/mail/` | Per-user inboxes (mbox format) | MUAs / MDAs |
| `/var/spool/postfix/` | Mail server queues | postfix |

> **The point of the family tree:** When something is broken, ask **"what kind of data did the service produce?"** — that names the subtree, which narrows the path to a single directory.

---

## 🔬 The Anatomy of `du -sh /var/*` — In One Diagram

```
$ sudo du -sh /var/* 2>/dev/null | sort -h | tail
8.0K   /var/yp
12K    /var/games
2.4M   /var/cache
24M    /var/spool
38M    /var/tmp
142M   /var/lib
2.1G   /var/log
  │       │
  │       └─ Subtree — one of the FHS-defined dirs
  └─ Disk usage (human-readable), single number per subtree

Reading the output left-to-right:
  - du -s         summarize (one number per argument, no per-file lines)
  - du -h         human-readable units (K, M, G)
  - /var/*        glob expands to one path per top-level subdir
  - 2>/dev/null   discard "Permission denied" noise from /var/lib/private etc.
  - sort -h       sort using human numeric prefixes (8K < 2M < 2G)
  - tail          show the largest few

If /var/log dominates: log rotation is behind or a service is screaming.
If /var/lib dominates: a database lives here.
If /var/cache dominates: someone enabled aggressive caching (dnf, mlocate).
If /var/spool dominates: queued work is backed up — mail or cron stalled.
```

> **Reading rule:** Never just `df /var` — always `du -sh /var/*`. The top-line answer is `/var/log` or `/var/lib`; the specific service inside is the actual culprit.

---

## 📚 `/var` Reference Table

| Task | Command | Notes |
|---|---|---|
| List top of `/var` | `ls /var` | First view |
| Per-subtree size | `sudo du -sh /var/* \| sort -h` | Find top consumer |
| Filesystem free | `df -h /var` | Capacity vs `du` reality |
| Recent system logs | `sudo tail /var/log/messages` | Pre-journald style |
| Auth log | `sudo tail /var/log/secure` | sshd/sudo/PAM events |
| Audit events | `sudo ausearch -ts today \| head` | Audit subsystem |
| Journald query | `sudo journalctl -p err -n 30` | Modern unified log |
| Cron status | `sudo tail /var/log/cron` | Cron dispatch + output |
| Logrotate dry-run | `sudo logrotate -d /etc/logrotate.conf` | What WOULD rotate |
| List rotated logs | `ls /var/log/*.gz` | Compressed history |
| Cleanup journal | `sudo journalctl --vacuum-time=14d` | Trim journal to 14 days |

> **Rule one of `/var`:** Never `rm /var/log/*` on a live system. Use `truncate -s 0 FILE` to zero a log while a daemon still has it open, or wait for `logrotate`.

---

## 🎯 Career Pathway Sidebar

| Level | Why this lab matters |
|---|---|
| **RHCSA candidate** | EX200 includes log-reading, journalctl, and "find the error in `/var/log/secure`" tasks. |
| **RHCE candidate** | Ansible logs to `/var/log/ansible.log` if configured; service state reads live in `/var/lib/SERVICE`. |
| **SRE / Platform** | This is the directory you live in during an incident — logs, journal, audit, queues, all here. |
| **DevOps** | Container layers under `/var/lib/containers/` can fill 100 GB silently. |
| **AI / MLOps** | If you forget to set `--logdir` and TensorBoard / MLflow defaults somewhere under `/var`, training fills the disk overnight. |

---

## 🔧 The 6 Tasks

> Six inspection phases that build the **enter → log-by-log → state-by-state → cache → spool → consumer → rotation** habit for `/var`.

---

### Task 1 — Inspect the top of `/var`

**Purpose:** Snapshot every top-level subtree under `/var` and confirm the FHS layout matches what RHEL 9 ships.

```bash
ls /var
echo "---"
ls -l /var
echo "---"
sudo du -sh /var/* 2>/dev/null | sort -h
echo "---"
df -h /var
```

**Human-Readable Breakdown:** Plain enumerate, then long-list to see ownership of each subtree (mostly `root:root`), then sum the size of each subtree sorted small→large, then show how much room `/var` itself has.

**Reading it left to right:** `ls -l` reveals that most subtrees are `root:root 755` but some — `mail/`, `spool/postfix/` — have service ownership. `du -sh /var/* \| sort -h` produces the per-subtree size ranking. `df -h /var` shows the filesystem capacity.

**The story:** A healthy RHEL 9 host has `/var/log` and `/var/lib` as the two largest subtrees, with everything else under 100 MB. If `/var/cache` or `/var/spool` is dominating, something is wrong.

**Expected output:**

```text
account
adm
cache
crash
db
empty
ftp
games
gopher
kerberos
lib
local
lock
log
mail
nis
opt
preserve
run
spool
tmp
yp
---
total 12
drwxr-xr-x.  2 root root    6 Jul  5  2024 account
drwxr-xr-x.  2 root root    6 Jul  5  2024 adm
drwxr-xr-x.  3 root root   17 Mar 12 10:02 cache
drwxr-xr-x.  2 root root    6 Jul  5  2024 crash
drwxr-xr-x.  3 root root   34 Mar 12 10:02 db
drwxr-xr-x.  3 root root   18 Mar 12 10:02 empty
drwxr-xr-x.  3 root root   17 Mar 12 10:02 lib
lrwxrwxrwx.  1 root root   11 Jul  5  2024 lock -> ../run/lock
drwxr-xr-x. 12 root root 4096 Mar 17 09:14 log
lrwxrwxrwx.  1 root root    6 Jul  5  2024 mail -> spool/mail
lrwxrwxrwx.  1 root root    6 Jul  5  2024 run -> ../run
drwxr-xr-x. 11 root root  146 Mar 17 09:14 spool
drwxrwxrwt.  3 root root   18 Mar 17 09:14 tmp
---
8.0K   /var/yp
12K    /var/games
2.4M   /var/cache
24M    /var/spool
38M    /var/tmp
142M   /var/lib
2.1G   /var/log
---
Filesystem      Size  Used Avail Use% Mounted on
/dev/mapper/rhel-var  20G  3.2G   17G  16% /var
```

**Switches**

| Token | Meaning |
|---|---|
| `ls /var` | Top-level enumeration |
| `ls -l` | Long format with ownership |
| `du -sh` | Summarize, human units |
| `sort -h` | Human-numeric sort |
| `df -h` | Filesystem free, human units |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `Permission denied` on some subdirs | Use `sudo`; some service dirs are mode 700 |
| `/var/run` shows as symlink to `/run` | Correct on modern RHEL — not a bug |
| `/var` on `/` (not separate) | Common on cloud images; layout still applies |

---

### Task 2 — Read the key files in `/var/log`

**Purpose:** Open the three canonical RHEL 9 log files — `messages`, `secure`, `audit/audit.log` — and see what each captures.

```bash
sudo ls -l /var/log | head -n 15
echo "---"
echo "=== /var/log/messages (last 5 lines) ==="
sudo tail -n 5 /var/log/messages

echo "=== /var/log/secure (last 5 lines) ==="
sudo tail -n 5 /var/log/secure

echo "=== /var/log/audit/audit.log (last 3 lines via ausearch) ==="
sudo ausearch -ts today 2>/dev/null | tail -n 12

echo "---"
echo "Compare against journald (same events, structured):"
sudo journalctl -n 5 --no-pager
```

**Human-Readable Breakdown:** List the contents of `/var/log/`, then peek at the last few lines of `messages`, `secure`, and `audit.log`. Finally, show that systemd's `journalctl` covers the same events in a structured form.

**Reading it left to right:** `messages` is rsyslog's general log — kernel, services, anything that writes via syslog. `secure` is the auth/sudo channel from rsyslog. `audit.log` is the binary-ish output of the Linux Audit subsystem (kernel-level event capture). `journalctl` is the systemd-era unified query interface that pulls from the journal binary store under `/var/log/journal/`.

**The story:** Most RHEL 9 hosts run **both** rsyslog (writing text logs to `/var/log/`) and systemd-journald (writing the binary journal to `/var/log/journal/`). They overlap heavily; for greenfield deployments, prefer `journalctl` queries. For legacy scripts, `tail -F /var/log/messages` still works.

**Expected output:**

```text
total 12044
-rw-------. 1 root           root      512 Mar 17 09:14 anaconda
-rw-r--r--. 1 root           root        0 Mar 12 10:02 boot.log
-rw-------. 1 root           root      237 Mar 17 09:14 boot.log-20260317.gz
drwx------. 2 root           root      230 Mar 17 03:00 audit
-rw-------. 1 root           root    12455 Mar 17 09:13 cron
-rw-------. 1 root           root        0 Mar 12 10:02 dmesg
-rw-------. 1 root           root    23811 Mar 17 09:14 messages
-rw-------. 1 root           root    19204 Mar 17 09:13 secure
...
---
=== /var/log/messages (last 5 lines) ===
Mar 17 09:13:55 webhost01 systemd[1]: Started Daily Cleanup of Temporary Directories.
Mar 17 09:14:01 webhost01 kernel: type=1400 audit(1742210041.137:55): avc:  denied  { read } ...
Mar 17 09:14:01 webhost01 systemd[1]: NetworkManager-dispatcher.service: Deactivated successfully.
Mar 17 09:14:02 webhost01 chronyd[918]: Selected source 162.159.200.123 (2.rhel.pool.ntp.org)
Mar 17 09:14:05 webhost01 systemd[1]: Started dnf makecache.

=== /var/log/secure (last 5 lines) ===
Mar 17 09:13:11 webhost01 sshd[12345]: Accepted publickey for alice from 10.0.0.10 port 52123 ssh2: ED25519 SHA256:abc...
Mar 17 09:13:11 webhost01 sshd[12345]: pam_unix(sshd:session): session opened for user alice(uid=1001) by (uid=0)
Mar 17 09:13:42 webhost01 sudo[12500]: alice : TTY=pts/0 ; PWD=/home/alice ; USER=root ; COMMAND=/bin/cat /var/log/secure
Mar 17 09:13:42 webhost01 sudo[12500]: pam_unix(sudo:session): session opened for user root(uid=0) by alice(uid=1001)
Mar 17 09:13:42 webhost01 sudo[12500]: pam_unix(sudo:session): session closed for user root

=== /var/log/audit/audit.log (last 3 lines via ausearch) ===
type=USER_AUTH msg=audit(1742210000.000:50): pid=12345 uid=0 ...
type=CRED_ACQ msg=audit(1742210000.137:51): pid=12345 uid=0 ...
type=USER_START msg=audit(1742210000.142:52): pid=12345 uid=0 ...
---
Compare against journald (same events, structured):
Mar 17 09:14:01 webhost01 systemd[1]: NetworkManager-dispatcher.service: Deactivated successfully.
Mar 17 09:14:02 webhost01 chronyd[918]: Selected source 162.159.200.123 (2.rhel.pool.ntp.org)
Mar 17 09:14:05 webhost01 systemd[1]: Started dnf makecache.
Mar 17 09:14:09 webhost01 dnf[12555]: Last metadata expiration check: 0:00:01 ago.
Mar 17 09:14:11 webhost01 systemd[1]: dnf-makecache.service: Deactivated successfully.
```

**Switches**

| Token | Meaning |
|---|---|
| `tail -n 5 FILE` | Last 5 lines |
| `ausearch -ts today` | Audit events since start of today |
| `journalctl -n 5` | Last 5 journal entries |
| `--no-pager` | Do not invoke `less` |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `messages` empty | rsyslog not running — `systemctl status rsyslog` |
| `audit.log` absent | `auditd` not started — `systemctl start auditd` |
| `journalctl: No journal files were found` | Persistent journal disabled — `mkdir -p /var/log/journal && systemctl restart systemd-journald` |

---

### Task 3 — Inspect `/var/lib` for RPM, DNF, and systemd state

**Purpose:** Look at the persistent state directories of three foundational components and understand what would be lost if you `rm -rf` any of them.

```bash
sudo ls /var/lib | head -n 20
echo "---"
sudo ls -la /var/lib/rpm/ | head
sudo du -sh /var/lib/rpm/
echo "---"
sudo ls -la /var/lib/dnf/ | head
sudo du -sh /var/lib/dnf/
echo "---"
sudo ls -la /var/lib/systemd/ | head
echo "---"
echo "What lives here that is NOT regeneratable:"
echo "  /var/lib/rpm/        — the package database (rebuilding requires reinstall)"
echo "  /var/lib/dnf/history/ — transaction history (dnf history list)"
echo "  /var/lib/systemd/coredump/ — captured crash dumps (forensic)"
```

**Human-Readable Breakdown:** Enumerate `/var/lib/` contents, then look at `rpm/`, `dnf/`, and `systemd/` one at a time with size. Conclude with a quick reminder of what would be permanently lost if these went away.

**Reading it left to right:** `/var/lib/rpm/` holds the **rpm database** — a Berkeley DB or sqlite store recording every installed package. Lose it and `rpm -qa` returns empty even though all binaries still work. `/var/lib/dnf/history` records every transaction (`dnf history list`); lose it and rollback is impossible. `/var/lib/systemd/` holds first-boot markers, random seeds, and coredump pointers.

**The story:** This is the directory you **never** clean to "free space." When `/var/lib` fills up, the answer is to grow the filesystem or move a specific service's state (e.g., `/var/lib/postgresql`) to a dedicated volume — not to delete.

**Expected output:**

```text
NetworkManager
alternatives
authselect
chrony
dav
dbus
dhclient
dnf
dnsmasq
games
gssproxy
logrotate
machines
misc
nfs
openvpn
PackageKit
plymouth
polkit-1
portreserve
postfix
rpm
selinux
sss
systemd
tuned
---
total 92456
drwxr-xr-x.  3 root root    4096 Mar 17 09:00 .
drwxr-xr-x. 53 root root    4096 Mar 17 09:14 ..
-rw-r--r--.  1 root root      40 Mar 17 09:00 .rpm.lock
-rw-r--r--.  1 root root 92340224 Mar 17 09:00 rpmdb.sqlite
-rw-r--r--.  1 root root   32768 Mar 17 09:00 rpmdb.sqlite-shm
-rw-r--r--.  1 root root  524288 Mar 17 09:00 rpmdb.sqlite-wal
90M  /var/lib/rpm/
---
total 16
drwxr-xr-x.  4 root root  4096 Mar 17 09:00 .
drwxr-xr-x. 53 root root  4096 Mar 17 09:14 ..
drwxr-xr-x.  2 root root  4096 Mar 17 09:00 history
drwxr-xr-x.  4 root root  4096 Mar 17 09:00 modules
24M  /var/lib/dnf/
---
total 12
drwxr-xr-x. 12 root      root      4096 Mar 17 09:14 .
drwxr-xr-x. 53 root      root      4096 Mar 17 09:14 ..
-rw-------.  1 root      root         0 Mar 12 10:02 .updated
drwxr-xr-x.  2 root      root         6 Mar 12 10:02 backlight
drwxr-xr-x.  3 root      root         6 Mar 12 10:02 coredump
drwx------.  3 root      root      4096 Mar 17 09:14 credential.secret
-rw-r--r--.  1 root      root       512 Mar 17 09:14 random-seed
drwxr-xr-x.  2 systemd-timesync systemd-timesync 6 Jul  5 2024 timesync
---
What lives here that is NOT regeneratable:
  /var/lib/rpm/        — the package database (rebuilding requires reinstall)
  /var/lib/dnf/history/ — transaction history (dnf history list)
  /var/lib/systemd/coredump/ — captured crash dumps (forensic)
```

**Switches**

| Token | Meaning |
|---|---|
| `/var/lib/rpm/` | RPM database |
| `rpmdb.sqlite` | Modern (RHEL 9) RPM database backend |
| `/var/lib/dnf/history/` | DNF transaction journal |
| `/var/lib/systemd/coredump/` | systemd-captured crash dumps |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `rpm -qa` returns nothing | `/var/lib/rpm` was destroyed — full restore required |
| `dnf history list` empty | `/var/lib/dnf/history/` purged — losing rollback capability |
| `journalctl --list-boots` empty | Persistent journal not configured |

---

### Task 4 — Inspect `/var/cache` and `/var/spool`

**Purpose:** See the difference between **regeneratable** cached data (`/var/cache`) and **must-not-lose** queued work (`/var/spool`).

```bash
sudo ls /var/cache
sudo du -sh /var/cache/* 2>/dev/null | sort -h
echo "---"
sudo ls /var/spool
sudo du -sh /var/spool/* 2>/dev/null | sort -h
echo "---"
echo "/var/cache — safe to wipe (regenerates on next use):"
echo "  e.g. sudo dnf clean all     -> rebuilds /var/cache/dnf"
echo "  e.g. sudo restorecon -R /   -> rebuilds /var/cache/selinux"
echo
echo "/var/spool — DO NOT WIPE (queued user/service work):"
echo "  /var/spool/cron       — per-user crontabs"
echo "  /var/spool/at         — at/batch jobs waiting to run"
echo "  /var/spool/mail       — local mail inboxes"
echo "  /var/spool/postfix    — outbound mail in transit"
```

**Human-Readable Breakdown:** Enumerate each subtree and size, then explicitly call out the rules: cache is throwaway, spool is sacred.

**Reading it left to right:** `/var/cache/dnf/` can be 1–2 GB. Wiping it costs you a few minutes of redownload, no permanent loss. `/var/spool/postfix/active/` may hold real undelivered email — wipe it and you lose customer messages.

**The story:** "I am out of disk in `/var`" → first instinct should be `dnf clean all` and `journalctl --vacuum-size=200M`. Both target cache-like data. Never touch `/var/spool` for cleanup.

**Expected output:**

```text
PackageKit
dnf
fontconfig
ldconfig
selinux
8.0K   /var/cache/PackageKit
44K    /var/cache/fontconfig
180K   /var/cache/ldconfig
2.1M   /var/cache/selinux
4.2M   /var/cache/dnf
---
anacron
at
cron
ctdb
lpd
mail
mqueue
plymouth
postfix
rwho
up2date
0      /var/spool/anacron
0      /var/spool/at
4.0K   /var/spool/cron
0      /var/spool/lpd
4.0K   /var/spool/mail
0      /var/spool/mqueue
4.0K   /var/spool/plymouth
20M    /var/spool/postfix
---
/var/cache — safe to wipe (regenerates on next use):
  e.g. sudo dnf clean all     -> rebuilds /var/cache/dnf
  e.g. sudo restorecon -R /   -> rebuilds /var/cache/selinux

/var/spool — DO NOT WIPE (queued user/service work):
  /var/spool/cron       — per-user crontabs
  /var/spool/at         — at/batch jobs waiting to run
  /var/spool/mail       — local mail inboxes
  /var/spool/postfix    — outbound mail in transit
```

**Switches**

| Token | Meaning |
|---|---|
| `dnf clean all` | Wipe `/var/cache/dnf` |
| `journalctl --vacuum-size=` | Cap journal size |
| `/var/spool/cron/USER` | Per-user crontab |
| `/var/spool/postfix/` | Mail server queues |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `dnf clean all` says nothing freed | Cache already empty |
| `/var/spool/postfix/deferred` growing | Mail backed up — investigate connectivity, not delete |
| Lost user crontab | Restore from backup of `/var/spool/cron/USER` |

---

### Task 5 — Find the top consumer with `du`

**Purpose:** Drill into `/var/log` and `/var/lib` to identify the single biggest file or subdirectory — the same drill an SRE runs during a disk-pressure incident.

```bash
echo "=== Top /var subtrees ==="
sudo du -sh /var/* 2>/dev/null | sort -h | tail -n 5

echo
echo "=== Largest 10 files anywhere under /var/log ==="
sudo find /var/log -type f -printf '%s %p\n' 2>/dev/null | sort -nr | head -n 10 | awk '{ printf "%6.1f MB  %s\n", $1/1048576, $2 }'

echo
echo "=== Largest 10 subdirs under /var/lib (one level deep) ==="
sudo du -sh /var/lib/*/ 2>/dev/null | sort -h | tail -n 10

echo
echo "=== journald binary journal size ==="
sudo journalctl --disk-usage 2>/dev/null
```

**Human-Readable Breakdown:** Re-rank the top of `/var`, then list the ten largest individual files under `/var/log`, the ten largest subdirectories under `/var/lib`, and finally the size of the systemd journal — usually a top-three consumer.

**Reading it left to right:** `find -type f -printf '%s %p\n'` produces "size path" pairs. `sort -nr` sorts numerically descending. `awk` converts bytes to MB. `journalctl --disk-usage` is the official query for journal storage footprint.

**The story:** On a typical RHEL 9 host the journal accounts for hundreds of MB; on a chatty host it grows multi-GB. After identifying the consumer, the fix is targeted — `journalctl --vacuum-size=` for journals, `logrotate --force` for rsyslog files, `dnf clean` for caches.

**Expected output:**

```text
=== Top /var subtrees ===
24M    /var/spool
38M    /var/tmp
142M   /var/lib
2.1G   /var/log
---
=== Largest 10 files anywhere under /var/log ===
 540.2 MB  /var/log/journal/abc123.../system.journal
 412.0 MB  /var/log/journal/abc123.../user-1001.journal
 184.1 MB  /var/log/messages
 142.3 MB  /var/log/secure
  88.7 MB  /var/log/audit/audit.log
  72.4 MB  /var/log/messages-20260310.gz
  56.0 MB  /var/log/dnf.log
  41.2 MB  /var/log/cron
  38.5 MB  /var/log/nginx/access.log
  22.1 MB  /var/log/nginx/error.log
---
=== Largest 10 subdirs under /var/lib (one level deep) ===
8.0K    /var/lib/yum/
12K     /var/lib/dhclient/
24M     /var/lib/dnf/
40M     /var/lib/sss/
56M     /var/lib/postgresql/13/main/
90M     /var/lib/rpm/
---
=== journald binary journal size ===
Archived and active journals take up 952.4M in the file system.
```

**Switches**

| Token | Meaning |
|---|---|
| `find -printf '%s %p\n'` | Size + path pairs |
| `sort -nr` | Numeric descending |
| `awk` byte→MB conversion | `$1/1048576` |
| `journalctl --disk-usage` | Journal footprint |

**Troubleshoot**

| Symptom | Fix |
|---|---|
| One log over 1 GB | Investigate logrotate config — `/etc/logrotate.d/SERVICE` |
| Journal multi-GB | `journalctl --vacuum-size=500M` |
| `du` permission errors | Run as root (`sudo -i`) |
| `find` very slow | Constrain to one subtree at a time |

---

### Task 6 — Capstone: audit every subtree and dry-run logrotate

**Task statement:** *"Produce a complete `/var` audit: per-subtree disk usage, top three log files by size, total journal size, and a `logrotate -d` dry-run showing what would rotate at the next run. Save it to `/tmp/var-audit.txt` and confirm it is non-empty."*

**Purpose:** Execute the canonical pre-incident audit — the same recipe an SRE runs weekly on a fleet and a capacity-planning engineer runs monthly.

```bash
mkdir -p /tmp/var-audit-work && cd /tmp/var-audit-work

{
  echo "=== /var AUDIT — $(hostname) — $(date -Iseconds) ==="
  echo
  echo "[1] Filesystem capacity for /var"
  df -h /var | awk 'NR==1 || /\/var/'

  echo
  echo "[2] Per-subtree disk usage"
  sudo du -sh /var/* 2>/dev/null | sort -h

  echo
  echo "[3] Top three log files by size"
  sudo find /var/log -type f -printf '%s %p\n' 2>/dev/null \
    | sort -nr | head -n 3 \
    | awk '{ printf "  %6.1f MB  %s\n", $1/1048576, $2 }'

  echo
  echo "[4] systemd journal disk usage"
  sudo journalctl --disk-usage 2>/dev/null | sed 's/^/  /'

  echo
  echo "[5] logrotate dry-run (what would rotate at next scheduled run)"
  sudo logrotate -d /etc/logrotate.conf 2>&1 \
    | grep -E '^(rotating|considering|removing|copying|renaming)' \
    | head -n 25 | sed 's/^/  /'

  echo
  echo "[6] Cleanup commands (DO NOT RUN unless intentional)"
  echo "  sudo dnf clean all"
  echo "  sudo journalctl --vacuum-time=14d"
  echo "  sudo logrotate -f /etc/logrotate.conf"
} | tee /tmp/var-audit.txt

wc -l /tmp/var-audit.txt
test -s /tmp/var-audit.txt && echo "AUDIT: file exists and is non-empty"
```

**Human-Readable Breakdown:** Six numbered sections — capacity, per-subtree size, top three log files, journal size, logrotate dry-run, and a cleanup-command cheat sheet (printed, **not executed**). The whole thing tees into `/tmp/var-audit.txt`.

**Layer stack you built:**

```text
/tmp/var-audit.txt                       <- the audit artifact
  ├── [1] df -h /var                      <- capacity baseline
  ├── [2] du -sh /var/*                   <- subtree ranking
  ├── [3] find /var/log + sort + head     <- top files in logs
  ├── [4] journalctl --disk-usage         <- journal-specific
  ├── [5] logrotate -d                    <- what's about to rotate
  └── [6] cleanup recipes (printed)       <- runbook reference
```

**The story:** This is the **canonical capacity-and-hygiene audit.** Sections `[1]`–`[2]` answer "is `/var` under pressure?" Section `[3]`–`[4]` answer "which log is the offender?" Section `[5]` answers "will the next logrotate help?" Section `[6]` is your runbook in one place. The whole audit takes about 10 seconds to run and produces evidence you can paste into an incident ticket.

**Expected verification output:**

```text
=== /var AUDIT — webhost01 — 2026-03-17T09:30:00-04:00 ===

[1] Filesystem capacity for /var
Filesystem      Size  Used Avail Use% Mounted on
/dev/mapper/rhel-var  20G  3.2G   17G  16% /var

[2] Per-subtree disk usage
8.0K   /var/yp
12K    /var/games
2.4M   /var/cache
24M    /var/spool
38M    /var/tmp
142M   /var/lib
2.1G   /var/log

[3] Top three log files by size
   540.2 MB  /var/log/journal/abc123.../system.journal
   184.1 MB  /var/log/messages
   142.3 MB  /var/log/secure

[4] systemd journal disk usage
  Archived and active journals take up 952.4M in the file system.

[5] logrotate dry-run (what would rotate at next scheduled run)
  rotating pattern: /var/log/messages /var/log/secure /var/log/cron /var/log/maillog ...
  considering log /var/log/messages
  rotating log /var/log/messages, log->rotateCount is 4
  renaming /var/log/messages.4.gz to /var/log/messages.5.gz (rotatecount 4, logstart 1, i 4)
  renaming /var/log/messages.3.gz to /var/log/messages.4.gz (rotatecount 4, logstart 1, i 3)
  renaming /var/log/messages.2.gz to /var/log/messages.3.gz (rotatecount 4, logstart 1, i 2)
  renaming /var/log/messages.1.gz to /var/log/messages.2.gz (rotatecount 4, logstart 1, i 1)
  renaming /var/log/messages to /var/log/messages.1
  copying /var/log/messages to /var/log/messages.1

[6] Cleanup commands (DO NOT RUN unless intentional)
  sudo dnf clean all
  sudo journalctl --vacuum-time=14d
  sudo logrotate -f /etc/logrotate.conf

40 /tmp/var-audit.txt
AUDIT: file exists and is non-empty
```

**Cleanup**

```bash
rm -rf /tmp/var-audit-work
rm -f /tmp/var-audit.txt
```

**Troubleshoot**

| Symptom | Fix |
|---|---|
| `logrotate -d` says "log does not need rotating" for everything | Logs not yet at size/age threshold — that is fine |
| `tee: /tmp/var-audit.txt: Permission denied` | `chmod 1777 /tmp` or write to `~root/var-audit.txt` |
| `find` complains "Permission denied" | Some subdirs are 700 — `sudo` runs it as root |
| `journalctl --disk-usage` returns 0 bytes | Persistent journaling disabled — see `/etc/systemd/journald.conf` `Storage=` |

---

## 🔍 `/var` Decision Guide

```
Need to act on /var on RHEL 9?
  │
  ├── "Find what filled the disk"
  │       └── ✅ `sudo du -sh /var/* \| sort -h \| tail`
  │
  ├── "Look at recent system events"
  │       └── ✅ `sudo journalctl -p err -n 50`  OR  `sudo tail /var/log/messages`
  │
  ├── "Look at recent auth events"
  │       └── ✅ `sudo tail /var/log/secure`  OR  `sudo journalctl _COMM=sshd -n 30`
  │
  ├── "Free space safely"
  │       └── ✅ `sudo dnf clean all`  +  `sudo journalctl --vacuum-time=14d`
  │
  ├── "Force rotation"
  │       └── ✅ `sudo logrotate -f /etc/logrotate.conf`
  │
  ├── "Move a service's state to its own volume"
  │       └── ✅ Stop service → rsync /var/lib/SERVICE → mount new device → start
  │
  └── "Investigate a crashed service"
          └── ✅ `coredumpctl list`  +  `coredumpctl info PID` (reads /var/lib/systemd/coredump/)
```

---

## ✅ Lab Checklist (6 Tasks)

- [ ] 01 Inspect top of `/var` and rank subtrees by size
- [ ] 02 Read `/var/log/messages`, `/var/log/secure`, `/var/log/audit/audit.log`, journald
- [ ] 03 Inspect `/var/lib/rpm/`, `/var/lib/dnf/`, `/var/lib/systemd/`
- [ ] 04 Distinguish `/var/cache` (wipeable) from `/var/spool` (sacred)
- [ ] 05 Find top consumer with `du`/`find` and `journalctl --disk-usage`
- [ ] 06 Capstone — full audit + `logrotate -d` dry-run report

---

## ⚠️ Common Pitfalls

| Mistake | Symptom | Fix |
|---|---|---|
| `rm /var/log/*` on a live host | Daemon still has FD open; disk not freed | `truncate -s 0 FILE` or `logrotate -f` |
| `rm -rf /var/lib/rpm` | RPM database lost forever | Restore from backup or full reinstall |
| Wiping `/var/spool/postfix` | Lost outbound email | Investigate why mail is deferred, do not wipe |
| Ignoring `journald` size | Disk fills silently | `SystemMaxUse=500M` in journald.conf |
| Symlinking `/var/log` to another fs | logrotate config breaks SELinux contexts | Use bind mounts or move at install time |
| Hand-editing rotated `.gz` files | Lose the rotation pointer | Let logrotate manage rotation |
| Mounting `/var` `noexec` | Some services break (postfix, dnf scripts) | Test in staging first |
| `chmod -R 777 /var` for "fix permissions" | Catastrophic security regression | Use `restorecon` to repair SELinux + RPM `--setperms` |

---

## 🎯 Career & Interview Strategy

**RHCSA candidate**
- Memorize the four log files: `/var/log/messages`, `/var/log/secure`, `/var/log/cron`, `/var/log/audit/audit.log`. Plus `journalctl`. The exam often shows a problem solvable purely by reading them.

**RHCE candidate**
- Ansible: `ansible.cfg`'s `log_path = /var/log/ansible.log` collects playbook output. Service state for managed apps almost always lives in `/var/lib/SERVICE`.

**SRE / Platform interview**
- "Walk me through a `/var` disk-full incident." Answer: `df -h /var`, `du -sh /var/*`, `find /var/log -size +100M`, then targeted cleanup. Avoid `rm` for state.

**DevOps**
- Container hosts: `/var/lib/containers/storage/` or `/var/lib/docker/` can be 50–200 GB. Plan storage from day zero.

**AI / MLOps**
- Training jobs that default `--logdir` to `/var/tmp` or `/var/log` can fill disks fast. Always pin `--logdir` to a dedicated dataset volume.

---

## 🔗 Related Labs

| Lab | Connection |
|---|---|
| [etc-directory](https://github.com/kelvintechnical/etc-directory) | Config in `/etc` controls what gets written to `/var` |
| [run-directory](https://github.com/kelvintechnical/run-directory) | `/var/run` is a symlink to `/run` on RHEL 9 |
| [tmp-directory](https://github.com/kelvintechnical/tmp-directory) | `/var/tmp` survives reboot, `/tmp` does not |
| [usr-directory](https://github.com/kelvintechnical/usr-directory) | Programs in `/usr` write their state into `/var` |
| [boot-directory](https://github.com/kelvintechnical/boot-directory) | `/var/log/boot.log` records what `/boot` started |
| [home-directory](https://github.com/kelvintechnical/home-directory) | Service accounts use `/var/lib/SERVICE` instead of `/home` |

---

## 👤 Author

**Kelvin R. Tobias**
[kelvinintech.com](https://kelvinintech.com) · [GitHub](https://github.com/kelvintechnical) · [LinkedIn](https://www.linkedin.com/in/kelvin-r-tobias-211949219)
