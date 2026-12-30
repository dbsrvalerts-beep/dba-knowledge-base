# MySQL 8.4 LTS on Ubuntu 24.04 — Install, Non-Default Datadir, Backup & Restore Tips

Dec 7, 2026 · @mighty master of 7 galaxies

## Contents

- [Scope and result](#scope-and-result)
- [1. MySQL 8.4 LTS repository](#1-mysql-84-lts-repository)
- [2. Install MySQL Server](#2-install-mysql-server)
- [5. Relocate the data directory to /u01](#5-relocate-the-data-directory-to-u01)
- [6. Configuration](#6-configuration)
    - [In /etc/mysql there are multiple files;To know Which file is which](#in-etcmysql-there-are-multiple-filesto-know-which-file-is-which)
    - [Verify before starting](#verify-before-starting)
    - [Drop-in alternative](#drop-in-alternative)
- [7. AppArmor](#7-apparmor)
    - [Fix — one alias line](#fix-one-alias-line)
    - [If it still fails](#if-it-still-fails)
- [8. Log rotation](#8-log-rotation)
- [9. Start, verify, reboot test](#9-start-verify-reboot-test)
    - [Reboot test](#reboot-test)
    - [Cleanup](#cleanup)
    - [If startup fails](#if-startup-fails)
- [10. Network access and firewall](#10-network-access-and-firewall)
    - [ufw](#ufw)
    - [Azure NSG](#azure-nsg)
    - [Remote root](#remote-root)
    - [Diagnosing a failed remote connection](#diagnosing-a-failed-remote-connection)
- [11. Database, users and grants](#11-database-users-and-grants)
    - [Application user](#application-user)
    - [What each privilege covers](#what-each-privilege-covers)
    - [Admin account for the restore](#admin-account-for-the-restore)
    - [Role-based alternative](#role-based-alternative)
    - [`FLUSH PRIVILEGES`](#flush-privileges)
    - [Verification](#verification)
    - [Credential handling](#credential-handling)
- [12. Backup with mydumper](#12-backup-with-mydumper)
    - [Chunking decides restore parallelism](#chunking-decides-restore-parallelism)
    - [Recommended dump command](#recommended-dump-command)
- [13. Restore with myloader](#13-restore-with-myloader)
    - [Key options](#key-options)
    - [Privileges a restore actually needs](#privileges-a-restore-actually-needs)
    - [Target-side settings for the load window](#target-side-settings-for-the-load-window)
    - [Reading the log](#reading-the-log)
    - [Do not run row counts while the restore is in flight](#do-not-run-row-counts-while-the-restore-is-in-flight)
- [14. Keeping long jobs alive](#14-keeping-long-jobs-alive)
    - [The right way — start detached](#the-right-way-start-detached)
    - [Rescue — a job already running in the foreground](#rescue-a-job-already-running-in-the-foreground)
    - [Diagnosing which window holds the job](#diagnosing-which-window-holds-the-job)
    - [Moving a running job into tmux](#moving-a-running-job-into-tmux)
    - [Client-side settings](#client-side-settings)
- [15. Verification queries](#15-verification-queries)
    - [Schema sizes](#schema-sizes)
    - [Per-table sizes](#per-table-sizes)
    - [Table, index and object counts](#table-index-and-object-counts)
    - [Exact row counts for every table](#exact-row-counts-for-every-table)
    - [Source vs target comparison](#source-vs-target-comparison)
- [16. Gotchas](#16-gotchas)
    - [MySQL Workbench does not work with 8.4](#mysql-workbench-does-not-work-with-84)
    - [`information_schema` statistics are cached](#information_schema-statistics-are-cached)
    - [`ORDER BY 'column name'` silently does nothing](#order-by-column-name-silently-does-nothing)
    - [The `mysql` system account](#the-mysql-system-account)
    - [Ownership split](#ownership-split)
    - [`mysql_secure_installation` is largely redundant on 8.4](#mysql_secure_installation-is-largely-redundant-on-84)
- [17. Outstanding items](#17-outstanding-items)

---

## Scope and result

MySQL 8.4.13 LTS runs on `selfhosted VM` with its data directory on a dedicated LVM volume at `/u01/mysql/data`, not the packaged default. The build survives reboot, AppArmor stays in enforce mode

| Item | Value \[Example\] |
|----|----|
| Host | `vm-bt-mysql-stage-01` (Azure VM, private IP `172.22.24.7`) |
| OS | Ubuntu 24.04.5 LTS (Noble Numbat), kernel 7.0.0-1020-azure |
| MySQL | 8.4.13 Community Server, from Oracle's APT repository |
| Data directory | `/u01/mysql/data` |
| RAM / CPU | 8 GB / 2 Cores |

The runbook covers storage provisioning, repository setup, installation, datadir relocation, AppArmor, log rotation, network access, user and grant creation, the mydumper backup, the myloader restore tips, and how to keep a long job alive when idle timeout hits. Every command below was run on this host in this order.

## 1. MySQL 8.4 LTS repository

Ubuntu 24.04 ships MySQL 8.0 in its own repositories, so 8.4 LTS requires Oracle's APT repository.

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y wget gnupg lsb-release

cd /tmp
wget https://dev.mysql.com/get/mysql-apt-config_0.8.40-1_all.deb
md5sum mysql-apt-config_0.8.40-1_all.deb

# expect: 981ff0a16aab27a0cd97f4c4ee49e9fd
```

Preseed the series selection so no interactive dialog appears, then install the config package:

```bash
echo "mysql-apt-config mysql-apt-config/select-server select mysql-8.4-lts" \
  | sudo debconf-set-selections
sudo DEBIAN_FRONTEND=noninteractive dpkg -i mysql-apt-config_0.8.40-1_all.deb
sudo apt update
```

What each piece does:

| Command | Effect |
|----|----|
| `debconf-set-selections` | Writes the answer to `mysql-apt-config/select-server` into debconf before install, so the ncurses menu is skipped. Fields are package, question, type, value. |
| `DEBIAN_FRONTEND=noninteractive` | Tells debconf never to prompt; uses preseeded or default answers. |
| `dpkg -i` | Installs the local `.deb`. This package installs **no** MySQL — its `postinst` writes `/etc/apt/sources.list.d/mysql.list` and the signing key. |
| `apt update` | Refreshes indexes so APT learns about the 8.4 packages. |

Gate the install on this check:

```bash
apt-cache policy mysql-server
```

`Candidate:` must read `8.4.13.1-1ubuntu24.04` from `repo.mysql.com`. If it reads `8.0.x` from `noble/main`, the series selection did not take — fix with `sudo dpkg-reconfigure mysql-apt-config` before going further.

## 2. Install MySQL Server

```bash
sudo apt install -y mysql-server
```

This pulls `mysql-community-server`, `mysql-community-client`, `mysql-common` and the mecab full-text packages — about 45 MB of archives, 293 MB installed.

Two prompts appear:

1.  **Root password** — set the `root@localhost` password.

2.  **Authentication plugin** — choose **Use Strong Password Encryption** (`caching_sha2_password`), the 8.4 default. Pick the legacy option only if old connectors cannot do SHA-2.

Verify the server came up on packaged defaults before changing anything:

```bash
systemctl status mysql --no-pager

mysql -u root -p -e "SELECT @@version, @@datadir;"
```

Expected at this stage:

```text
+-----------+-----------------+
| @@version | @@datadir       |
+-----------+-----------------+
| 8.4.13    | /var/lib/mysql/ |
+-----------+-----------------+
```

The service is enabled on boot automatically — the package creates the symlink into `multi-user.target.wants`.

## 5. Relocate the data directory to /u01

The Debian packaging initialises the datadir during the install, so there is no clean way to install directly into a non-default path. Install normally, then move before the instance holds real data.

Stop the server first — copying InnoDB files from a running instance produces a torn, unrecoverable datadir.

```bash
sudo systemctl stop mysql
systemctl is-active mysql        # must print: inactive
```

Copy: Ownership and mode — MySQL refuses to start if the datadir is group- or world-writable:

```bash
sudo mkdir -p /u01/mysql/data
sudo chown -R mysql:mysql /u01/mysql
sudo chmod 750 /u01/mysql/data
```

```bash
sudo rsync -aAXH --info=progress2 /var/lib/mysql/ /u01/mysql/data/
```

- `-a` archive: recursive, preserves ownership, permissions, timestamps, symlinks

- `-A` ACLs, `-X` extended attributes, `-H` hard links

Verify before discarding the original:

```bash
sudo du -sb /var/lib/mysql /u01/mysql/data    # byte counts must match
sudo diff -rq /var/lib/mysql /u01/mysql/data  # must print nothing
sudo ls -la /u01/mysql/data | head -20
```

Rename the original rather than deleting it:

```bash
sudo mv /var/lib/mysql /var/lib/mysql_org
```

**Keep the datadir one level down.** MySQL treats every subdirectory inside the datadir as a schema, so `datadir = /u01/mysql` with sibling `log/`, `tmp/` or `binlog/` directories would make them appear as databases. `/u01/mysql/data` leaves `/u01/mysql` free for siblings.

**`Note: auto.cnf [in mysql data folder]` carries this server's `server_uuid`.** `rsync` moves it across, which is correct here — but if this VM is ever cloned to build a replica, delete `auto.cnf` on the clone before first start, or both servers claim the same UUID and replication refuses to connect.

Left at packaged defaults on this host: `/var/lib/mysql-files` (`secure_file_priv`) and `/var/lib/mysql-keyring`. Those directories must stay in place.

**MySQL Directory Structure & File Reference on Ubuntu**

*Complete Filesystem Hierarchy, Binaries, Security Sandboxes, Configuration & Data Internals (MySQL 8.x)*

Standard Ubuntu APT installations follow the Linux Filesystem Hierarchy Standard (FHS), separating executables, configuration files, runtime sockets, logs, security sandboxes, and database storage across distinct directories. This reference document maps every MySQL directory and key file on Ubuntu.

**1. System-Wide Directory Structure**

------------------------------------------------------------------------

| **Directory / Path** | **Role** | **Usage & Key Contents** |
|----|----|----|
| **/usr/sbin/** | **Server Daemon** | Contains mysqld, the core background database engine executable. |
| **/usr/bin/** | **Client & CLI Utilities** | Contains user-facing tools: mysql, mysqldump, mysqladmin, mysqlcheck, mysqlimport, mysqlshow, mysqlslap, and mysql_config_editor. |
| **/etc/mysql/** | **Configuration Files** | Modular configuration hierarchy controlling server engine settings, client defaults, and backup parameters. |
| **/var/lib/mysql/** | **Data Directory (datadir)** | Primary storage for all databases, InnoDB tablespaces, data dictionary, binary logs, and SSL/RSA keys. |
| **/var/lib/mysql-files/** | **Import/Export Sandbox** | Restricted staging area enforced by secure_file_priv for LOAD DATA INFILE and SELECT ... INTO OUTFILE queries. |
| **/var/lib/mysql-keyring/** | **Encryption Key Vault** | Isolated directory for storing master encryption keys when Data-at-Rest (Transparent Data) Encryption is enabled. |
| **/var/log/mysql/** | **Log Files** | Stores error.log (startup, shutdown, and crash diagnostics), plus slow query and general query logs when enabled. |
| **/var/run/mysqld/** | **Runtime Files (Temporary)** | Created dynamically while the service runs; contains mysqld.sock (local Unix socket) and mysqld.pid (process ID). |
| **/usr/lib/mysql/plugin/** | **Plugins & Components** | Shared object (.so) libraries for authentication plugins, audit logs, keyring components, and group replication. |
| **/usr/share/mysql/** | **Static Shared Resources** | Localized error message files, character set definitions, collations, and timezone SQL scripts. |
| **/usr/share/doc/mysql\*** | **Documentation** | Package changelogs, copyright notices, and Ubuntu-specific README documentation. |
| **/lib/systemd/system/** | **Systemd Service Unit** | Contains mysql.service, defining service startup, restart policies, and runtime permissions for systemd. |
| **/etc/apparmor.d/** | **AppArmor Security Profile** | Contains usr.sbin.mysqld, enforcing kernel-level access controls on which filesystem paths MySQL may access. |

**2. Dedicated Security Sandboxes (/var/lib/mysql-\*)**

------------------------------------------------------------------------

| **Directory** | **System Variable / Feature** | **Security Purpose & Behavior** |
|----|----|----|
| **/var/lib/mysql-files/** | **secure_file_priv** | Prevents users with the FILE privilege from reading arbitrary OS files (e.g., /etc/passwd) or writing scripts outside this folder. Remains empty unless file import/export SQL commands are executed. |
| **/var/lib/mysql-keyring/** | **Keyring Component / Plugin** | Separates master encryption keys from encrypted database backups in /var/lib/mysql. Pre-authorized in AppArmor. Remains empty unless Data-at-Rest encryption is configured. |

**3. Inside /etc/mysql/ (Configuration Hierarchy)**

------------------------------------------------------------------------

| **File Path** | **Scope** | **Purpose & Editing Guidance** |
|----|----|----|
| **/etc/mysql/my.cnf** | **Master Entry Point** | Symlinked via /etc/alternatives/my.cnf; includes configuration snippets from conf.d/ and mysql.conf.d/. |
| **/etc/mysql/mysql.conf.d/mysqld.cnf** | **Server Daemon Config** | Primary server configuration file. Edit here to adjust bind-address, port, datadir, InnoDB buffer pool, and logging. |
| **/etc/mysql/mysql.conf.d/mysql.cnf** | **Client Config** | Default options applied to the standard mysql command-line client. |
| **/etc/mysql/conf.d/mysql.cnf** | **Global Client Overrides** | Additional user-level overrides for MySQL client utilities. |
| **/etc/mysql/conf.d/mysqldump.cnf** | **Backup Tool Config** | Default parameters for mysqldump (such as quick mode, quote-names, and max_allowed_packet). |
| **/etc/mysql/debian.cnf** | **System Maintenance** | Auto-generated credentials used by Ubuntu maintenance and logrotate scripts. Do not manually edit or delete. |

**4. Inside /var/lib/mysql/ (Data & Engine Internals)**

------------------------------------------------------------------------

| **File / Subdirectory** | **Component Type** | **Storage Role & Technical Usage** |
|----|----|----|
| **&lt;database_name&gt;/** | **User Schema Folder** | One folder per user database. Contains individual &lt;table_name&gt;.ibd files holding both table rows and indexes. |
| **mysql/** | **System Schema** | Stores user accounts, passwords, roles, privileges, and timezone tables. |
| **performance_schema/** | **Monitoring Schema** | Internal schema tables tracking server execution metrics, waits, and memory usage. |
| **sys/** | **Helper Views Schema** | Provides human-readable views summarizing data from performance_schema. |
| **mysql.ibd** | **Data Dictionary** | Unified InnoDB tablespace storing all table schemas, column definitions, and metadata (replaces legacy .frm files). |
| **ibdata1** | **System Tablespace** | Stores InnoDB change buffer, doublewrite metadata, and internal system structures. |
| **ib_16384_0.dblwr (etc.)** | **Doublewrite Buffer** | Protects data integrity against partial page writes caused by sudden power loss or OS crashes. |
| **innodb_redo/ (ib_redo\*)** | **Redo Logs** | Sequential crash-recovery logs ensuring durability of committed transactions (replaces ib_logfile0/1 in MySQL 8.0.30+). |
| **innodb_temp/** | **Temporary Tablespaces** | Stores internal temporary tables created during large sorts, GROUP BY, or complex JOIN queries. |
| **undo_001, undo_002** | **Undo Tablespaces** | Retains previous row versions to support transaction rollbacks and Multi-Version Concurrency Control (MVCC). |
| **ib_buffer_pool** | **Buffer Pool Dump** | Saves frequently accessed page IDs on shutdown so InnoDB warms up its memory cache rapidly on restart. |
| **binlog.000001 & .index** | **Binary Logs** | Records all database modifications sequentially for point-in-time recovery and primary-replica replication. |
| **auto.cnf** | **Server Identity** | Auto-generated unique server_uuid required for replication topology identification. |
| **ca.pem, server-\*.pem** | **SSL/TLS Certificates** | Auto-generated Certificate Authority, server certificate, and private key for encrypted client connections. |
| **private_key.pem, public_key.pem** | **RSA Key Pair** | Used for secure password exchange under caching_sha2_password over unencrypted connections. |
| **mysql_upgrade_history** | **Upgrade Log** | JSON file recording the history of MySQL server version upgrades performed against this data directory. |

**5. Quick Verification Commands on Ubuntu**

------------------------------------------------------------------------

| **Command** | **Purpose** |
|----|----|
| **which mysqld && which mysql** | Verify exact binary paths for the server daemon and CLI client. |
| **mysql -e "SHOW VARIABLES LIKE 'datadir';"** | Confirm the active data directory path configured in the running server. |
| **mysql -e "SHOW VARIABLES LIKE 'secure_file_priv';"** | Verify the active import/export sandbox folder. |
| **dpkg -L mysql-server-core-8.0 mysql-server-8.0** | List every file installed on the filesystem by the core Ubuntu MySQL server packages. |

## 6. Configuration

The relocation is **config-only**. No environment variables, no shell profile changes, and no systemd unit edits are needed — `ExecStart` is a bare `/usr/sbin/mysqld` with no `--datadir`.

Find the single line that needs changing:

```bash
grep -rn 'datadir' /etc/mysql/
# /etc/mysql/mysql.conf.d/mysqld.cnf:33:datadir = /var/lib/mysql
```

Edit it:

```bash
sudo cp /etc/mysql/mysql.conf.d/mysqld.cnf /etc/mysql/mysql.conf.d/mysqld.cnf.bak
and change 
datadir         = /u01/mysql/data
```

```ini
log-error       = /u01/mysql/data/error.log
```

### In /etc/mysql there are multiple files;To know Which file is which

| Path | Role |
|----|----|
| `/etc/mysql/mysql.conf.d/mysqld.cnf` | **The server config.** Edit this. Ships with only four settings — `pid-file`, `socket`, `datadir`, `log-error`. |
| `/etc/mysql/my.cnf` | Symlink managed by `update-alternatives`; only `!includedir` lines. Leave alone. |
| `/etc/mysql/my.cnf.fallback` | Backup used if the symlink breaks. Leave alone. |
| `/etc/mysql/mysql.cnf` | Further include directives. Leave alone. |
| `/etc/mysql/conf.d/mysql.cnf` | `[mysql]` client section. Leave alone. |

Only four parameters in `mysqld.cnf` is normal. MySQL's roughly 600 system variables all have defaults compiled into the binary; the config file exists only to override them. There is no exhaustive parameter file on disk, unlike an Oracle `pfile`.

To see what is actually in effect, and where each value came from:

```sql
SHOW GLOBAL VARIABLES;

SELECT VARIABLE_NAME, VARIABLE_SOURCE, VARIABLE_PATH, VARIABLE_VALUE
FROM performance_schema.variables_info vi
JOIN performance_schema.global_variables gv USING (VARIABLE_NAME)
WHERE VARIABLE_SOURCE <> 'COMPILED'
ORDER BY VARIABLE_NAME;
```

`VARIABLE_SOURCE` is the closest equivalent to `v$parameter.ISDEFAULT`: `COMPILED`, `GLOBAL` (a config file, named in `VARIABLE_PATH`), `COMMAND_LINE`, `DYNAMIC`, `PERSISTED`.

### Verify before starting

```bash
sudo -u mysql mysqld --verbose --help 2>/dev/null \
  | grep -E '^(datadir|tmpdir|log-error|secure-file-priv|log-bin) '
```

This parses the full config set without starting the server. It must print `/u01/mysql/data/`. This is the gate — do not proceed until it does.

### Drop-in alternative

`mysqld.cnf` is a dpkg *conffile*, so a package upgrade prompts "keep local / install maintainer's version". A drop-in avoids that and keeps tuning visibly separate:

```bash
sudo vi /etc/mysql/mysql.conf.d/z-custom.cnf
```

Files in `mysql.conf.d/` are read alphabetically and the last value wins, so a `z-` prefix overrides `mysqld.cnf`. Never set the same parameter in both files.

Also note MySQL 8's `SET PERSIST` writes to `/u01/mysql/data/mysqld-auto.cnf`, a third place config can live:

```bash
sudo cat /u01/mysql/data/mysqld-auto.cnf 2>/dev/null
```

## 7. AppArmor

This is the step that catches people out. A datadir relocation that works unchanged on RHEL is **silently denied on Ubuntu** unless AppArmor is handled — the same class of problem as forgetting `restorecon` under SELinux, with different tooling.

AppArmor is path-based, not label-based: the shipped profile grants `/var/lib/mysql/** rwk,` and `/u01/mysql/data` is simply not mentioned. With the profile in enforce mode, `mysqld` is blocked from its own datadir and fails to start.

Check whether a profile is loaded and in which mode:

```bash
sudo aa-status | grep -i mysqld
ls -l /etc/apparmor.d/usr.sbin.mysqld

sudo aa-status | sed -n '/enforce mode/,/profiles are in complain/p' | grep -q mysqld \
  && echo "ENFORCE - must fix before starting" || echo "complain - would only log"
```

On this host: `/usr/sbin/mysqld` loaded, **enforce** mode.

### Fix — one alias line

```bash
echo "alias /var/lib/mysql/ -> /u01/mysql/data/," | sudo tee -a /etc/apparmor.d/tunables/alias
sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.mysqld
sudo systemctl restart apparmor
```

`alias <from> -> <to>,` makes every existing rule written against `<from>` apply to `<to>` as well. Trailing slashes and the trailing comma are required syntax.

This is preferable to enumerating explicit rules in `/etc/apparmor.d/local/usr.sbin.mysqld`, because it stays correct when a package update adds rules to the shipped profile.

### If it still fails

```bash
sudo grep DENIED /var/log/syslog | tail -20
sudo dmesg | grep -i apparmor | tail -20
```

`apparmor="DENIED"` lines name the exact path and permission missing. Add them to `/etc/apparmor.d/local/usr.sbin.mysqld` and re-parse. Note that the `k` permission is file locking — InnoDB needs it, and omitting it produces a confusing "Can't lock file" at startup.

To collect every denial in one startup attempt rather than fixing them one at a time, flip just this profile to complain mode, start, read the log, then switch back:

```bash
sudo aa-complain /usr/sbin/mysqld
sudo aa-enforce  /usr/sbin/mysqld
```

Do not leave a stage box running with the profile disabled — the difference from production will not surface until the same change is attempted there.

## 8. Log rotation

Oracle's `mysql-community-server` package ships **no** logrotate config — Ubuntu's own `mysql-server` does, which is why `/etc/logrotate.d/mysql-server` does not exist here. Confirm:

```bash
ls -l /etc/logrotate.d/ | grep -i mysql
```

Empty output means the error log never rotates. Create it:

```bash
sudo tee /etc/logrotate.d/mysql >/dev/null <<'EOF'
/u01/mysql/data/error.log {
        daily
        rotate 14
        missingok
        notifempty
        compress
        delaycompress
        copytruncate
        create 640 mysql mysql
}
EOF

sudo logrotate -d /etc/logrotate.d/mysql
```

`copytruncate` is the important directive. It copies the file then truncates the original in place, so `mysqld` keeps writing to the same inode and needs no signal. Without it, rotation renames the file and `mysqld` silently keeps logging to the renamed one — the live `error.log` stays empty forever. That is the classic mistake with this particular log.

The alternative is a `postrotate` block calling `mysqladmin flush-logs`, which avoids the small race window where lines can be lost during the copy. It needs credentials via `/etc/mysql/debian.cnf`, which Oracle's packages do not ship.

`-d` is a dry run. On first run it reports "log has already been rotated" because no state file existed and logrotate recorded the current time as the baseline; rotation begins the next day.

This is a one-time setup per server. `logrotate.timer` fires daily and processes everything in `/etc/logrotate.d/`:

```bash
systemctl list-timers logrotate.timer --no-pager
```

Note the error log path on this host resolved to `/u01/mysql/data/error.log`, not the packaged `/var/log/mysql/error.log` — the `log-error` line in `mysqld.cnf` was changed along with `datadir`. The logrotate config above matches that.

## 9. Start, verify, reboot test

```bash
sudo systemctl start mysql
systemctl status mysql --no-pager
sudo tail -40 /u01/mysql/data/error.log
```

Confirm the resolved paths:

```sql
SELECT @@datadir, @@version, @@log_error, @@log_bin_basename\G
```

Result on this host:

```text
         @@datadir: /u01/mysql/data/
         @@version: 8.4.13
       @@log_error: /u01/mysql/data/error.log
@@log_bin_basename: /u01/mysql/data/binlog
```

Binary logs are on by default in 8.4 and live inside the datadir under the default basename, so they moved with the data automatically.

Confirm nothing still holds a file handle on the old path:

```bash
sudo lsof -p "$(systemctl show -p MainPID --value mysql)" | grep -c '/var/lib/mysql'
# must print: 0
```

### Reboot test

This is the real gate — it catches a bad fstab entry or a missed AppArmor rule now rather than during an incident.

```bash
sudo systemctl enable mysql
sudo reboot
```

After it returns:

```bash
df -h /u01
systemctl status mysql --no-pager
mysql -u root -p -e "SELECT @@datadir;"
sudo grep DENIED /var/log/syslog | tail -10
```

All four passed on this host.

### Cleanup

Once satisfied, reclaim the parked copy:

```bash
ls -ld /var/lib/mysql* 2>/dev/null
sudo rm -rf /var/lib/mysql_org
```

### If startup fails

```bash
sudo tail -60 /u01/mysql/data/error.log
sudo journalctl -u mysql -n 60 --no-pager
sudo grep DENIED /var/log/syslog | tail -20
```

A permission error with no AppArmor denial almost always means ownership or mode on `/u01/mysql/data`.

## 10. Network access and firewall

```sql
SELECT @@bind_address, @@port;
-- * | 3306
```

`*` means `mysqld` listens on all interfaces, IPv4 and IPv6. No config change was needed — `mysqld.cnf` has no `bind-address` line, so it takes the 8.4 default. (Ubuntu's own packages set `127.0.0.1`, which would have required a change.)

```bash
sudo ss -tlnp | grep 3306
# LISTEN 0 151  *:3306   users:(("mysqld",pid=987,fd=21))
# LISTEN 0 70   *:33060  users:(("mysqld",pid=987,fd=19))
```

`33060` is the X protocol (MySQL Shell document store). If nothing uses it, close the listener with `mysqlx = 0` in `mysqld.cnf`.

### ufw

```bash
sudo ufw status verbose
sudo ufw allow 3306/tcp
```

On this host `ufw status` reports **inactive**, so it filters nothing and the `allow` rule is stored but dormant. Note the two outputs look contradictory but are not:

- `systemctl status ufw` showing `active (exited)` only means the init script ran and exited.

- `ufw status` is the authoritative answer. `inactive` means no rules are applied — hence `ufw reload` replying "Firewall not enabled (skipping reload)".

Leaving ufw off is the normal Azure pattern; the NSG does this job, and enabling ufw adds a second place to debug.

### Azure NSG

The NSG is the only thing in front of port 3306.

```bash
az network nsg rule list --nsg-name <nsg> --resource-group <rg> -o table

az network nsg rule create \
  --resource-group <rg> --nsg-name <nsg> \
  --name allow-mysql-3306 --priority 1010 \
  --direction Inbound --access Allow --protocol Tcp \
  --source-address-prefixes 10.0.1.0/24 \
  --destination-port-ranges 3306
```

Narrow `--source-address-prefixes` to the specific subnet or host. Accounts on this instance are created with host `'%'`, so the NSG is what actually limits who can reach the port.

### Remote root

`root` exists only as `root@localhost` and cannot connect remotely:

```text
ERROR 1045 (28000): Access denied for user 'root'@'4.240.101.146' (using password: YES)
```

That error proves the network path works — an auth rejection, not a timeout. The fix is to connect as an application or admin account, not to create `root@'%'`. For admin work, SSH to the host and use the local socket.

### Diagnosing a failed remote connection

| Symptom         | Cause                              |
|-----------------|------------------------------------|
| Hangs / timeout | NSG blocking                       |
| `Access denied` | Network fine; credentials or grant |
| Connects        | Done                               |

## 11. Database, users and grants

### Application user

```sql
CREATE DATABASE staging_db
  CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;

CREATE USER 'staging_db_user'@'%' IDENTIFIED BY '<password>';

GRANT SELECT, INSERT, UPDATE, DELETE,
      CREATE, ALTER, DROP, INDEX, REFERENCES,
      CREATE VIEW, SHOW VIEW,
      CREATE ROUTINE, ALTER ROUTINE, EXECUTE,
      CREATE TEMPORARY TABLES, LOCK TABLES,
      TRIGGER, EVENT
ON staging_db.* TO 'staging_db_user'@'%';
```

Database-level grants work on a database that does not exist yet — the row sits in `mysql.db` until the schema is created. (Table-level grants do error if the table is absent.) Because `CREATE` is granted, the user can create `staging_db` itself, so a dump containing `CREATE DATABASE` restores without root.

`utf8mb4` is the 8.4 default and the only one to use; the legacy `utf8` alias is 3-byte and cannot store emoji or some CJK characters.

### What each privilege covers

| Group | Privileges | Purpose |
|----|----|----|
| DML | `SELECT, INSERT, UPDATE, DELETE` | Row operations |
| DDL | `CREATE, ALTER, DROP, INDEX, REFERENCES` | Tables and indexes; `REFERENCES` is required for foreign keys |
| Objects | `CREATE VIEW, SHOW VIEW, CREATE ROUTINE, ALTER ROUTINE, EXECUTE, TRIGGER, EVENT` | Views, procedures, functions, triggers, scheduled events |
| Session | `CREATE TEMPORARY TABLES, LOCK TABLES` | Temp tables; `LOCK TABLES` is needed by `mysqldump` without `--single-transaction` |

Deliberately excluded: `GRANT OPTION`, `FILE`, `SUPER`, `RELOAD`, `PROCESS`, `SHUTDOWN`, `REPLICATION *`.

### Admin account for the restore

```sql
CREATE USER 'btadmin'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON *.* TO 'btadmin'@'%' WITH GRANT OPTION;
```

At global level `ALL PRIVILEGES` grants every static privilege including the legacy `SUPER`, **and** every dynamic privilege registered at that moment — `SYSTEM_VARIABLES_ADMIN`, `SET_USER_ID`, `BACKUP_ADMIN`, `CONNECTION_ADMIN` and the rest. It does not cover `PROXY`, nor dynamic privileges registered later by a component installed afterwards.

Scoping this account to the backup host's IP rather than `'%'` gives identical capability with the exposure closed:

```sql
CREATE USER 'btadmin'@'4.240.101.146' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON *.* TO 'btadmin'@'4.240.101.146' WITH GRANT OPTION;
```

### Role-based alternative

Cleaner once there is more than one app user:

```sql
CREATE ROLE 'app_rw';
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, ALTER, DROP, INDEX, REFERENCES,
      CREATE VIEW, SHOW VIEW, CREATE ROUTINE, ALTER ROUTINE, EXECUTE,
      CREATE TEMPORARY TABLES, LOCK TABLES, TRIGGER, EVENT
ON staging_db.* TO 'app_rw';

CREATE USER 'other_user'@'%' IDENTIFIED BY '<password>';
GRANT 'app_rw' TO 'other_user'@'%';
SET DEFAULT ROLE ALL TO 'other_user'@'%';
```

`SET DEFAULT ROLE` has no Oracle equivalent and is the step people forget — without it the user connects with no privileges active at all. Check with `SELECT CURRENT_ROLE();`, which must not return `NONE`.

### `FLUSH PRIVILEGES`

Not needed after `GRANT`, `REVOKE`, `CREATE USER`, `ALTER USER`, `DROP USER` or `SET PASSWORD` — all of those update disk and the in-memory privilege cache themselves. It is only required after modifying the grant tables directly with DML, which is discouraged anyway.

### Verification

```sql
SHOW GRANTS FOR 'staging_db_user'@'%';
SELECT user, host, plugin FROM mysql.user ORDER BY user;
SELECT db, user, host FROM mysql.db ORDER BY db;
```

Test as the user — `SHOW DATABASES` should list only `staging_db` and `information_schema`:

```bash
mysql -u staging_db_user -p -h 127.0.0.1 -P 3306 staging_db
```

```sql
SELECT CURRENT_USER(), DATABASE();
CREATE TABLE t1 (id INT PRIMARY KEY, v VARCHAR(20));
INSERT INTO t1 VALUES (1,'ok');
DROP TABLE t1;
SHOW DATABASES;
```

### Credential handling

Use a login path so no password appears on a command line or in `ps`:

```bash
mysql_config_editor set --login-path=staging --host=127.0.0.1 --user=staging_db_user --password
mysql --login-path=staging staging_db
```

After a session where a password was typed inline: `rm -f ~/.mysql_history`.

## 12. Backup with mydumper

Run from the backup host (`BackupPrimaryDBTablesV2`) against Browntape production on Azure Database for MySQL.

```text
======================================================
Backup Started  : 2026-12-07 12:29:51
Host            : browntape-production.mysql.database.azure.com
Output Location : /u01/backup/mydump_VAPT_Tenant
Threads         : 2
Backup Status   : SUCCESS
Elapsed Time    : 1181 seconds
Exit Code       : 0
======================================================
```

### Chunking decides restore parallelism

This is the single most important option, and it is set at **dump** time — it cannot be fixed later at restore time.

The data from every table is written into a separate file. With `--rows`, each chunk of a table goes into its own file instead:

| Dump | File names | Restore behaviour |
|----|----|----|
| Without `--rows` | `db.table.sql` | One big table = one file = **one thread**. Every other thread idles while it loads serially. |
| With `--rows` | `db.table.00000.00001.sql` | myloader loads chunks of the same table in parallel. |

Check which you have:

```bash
ls /u01/backup/mydump_VAPT_Tenant/ | head -20
ls /u01/backup/mydump_VAPT_Tenant/ | grep -c '\.[0-9]*\.sql'
```

The VAPT dump was chunked — file names such as `staging_db.queue_results.00000.00001.sql` appeared in the restore log, and 306 data files covered 244 tables.

### Recommended dump command

```bash
mydumper -h <src> -u <user> -p <pw> -B staging_db \
  --rows=500000 \
  --threads=8 \
  --compress \
  --trx-consistency-only \
  --outputdir /u01/backup/dump
```

`--rows` also accepts `MIN:START_AT:MAX` for adaptive chunking — it doubles the chunk size if a query takes under a second and halves it if over two, which handles uneven tables:

```bash
--rows=100000:500000:2000000
```

If a dump was taken unchunked and a single huge table is bottlenecking the restore, re-dumping with `--rows` almost always costs less wall-clock time than letting one thread grind through it.

## 13. Restore with myloader

The command actually run:

```bash
myloader --defaults-file=/etc/mydumper.cnf \
  --host=40.64.25.207 \
  --user=btadmin --password=<pw> \
  --directory=/u01/backup/mydump_VAPT_Tenant \
  --threads=2 \
  --innodb-optimize-keys \
  --overwrite-tables \
  --source-data=0 \
  --queries-per-transaction=50000 \
  --logfile=/u01/backup/restore_VAPT.log -v 3
```

Result: 2.1 GB loaded into `staging_db`, 244 tables, 306 data files.

### Key options

| Option | Effect |
|----|----|
| `--threads` | Restore threads. `2` is conservative; with chunked files and 8 vCPUs, `8` would likely halve wall-clock time. |
| `--max-threads-per-table` | Maximum threads per table, defaults to `--threads`. Lower it if one huge table starves the rest. |
| `--optimize-keys` | Creates tables without indexes and adds them after the table's data loads. Options: `AFTER_IMPORT_PER_TABLE` (default), `AFTER_IMPORT_ALL_TABLES`, `SKIP`. |
| `--queries-per-transaction` | INSERTs per transaction. `50000` is a reasonable bulk-load value. |
| `--logfile` | Sends myloader's output to a file instead of the terminal. |

`--innodb-optimize-keys` as used above is **deprecated** — use `--optimize-keys` going forward. On a restore with many large tables, `AFTER_IMPORT_ALL_TABLES` sometimes wins because index builds then do not compete with ongoing data loads. This matters because index creation on a big table is single-threaded and can take hours.

### Privileges a restore actually needs

The plain `staging_db_user` grants are not sufficient. Three things commonly fail:

1.  **`DEFINER` clauses.** `mysqldump`/`mydumper` write ``DEFINER=`root`@`localhost` `` into views, triggers, routines and events. Restoring as another user raises `ERROR 1227 ... you need (at least one of) the SUPER or SET_USER_ID privilege(s)`. Either grant `SET_USER_ID`, or strip them:

    ```bash
    sed -E 's/DEFINER=`[^`]+`@`[^`]+`//g' dump.sql > dump_nodef.sql
    ```

2.  **GTID statements.** After import, myloader executes `SET GLOBAL gtid_purged` with the value from the metadata file — that needs `SYSTEM_VARIABLES_ADMIN`. Avoid with `--source-data=0` (used here) or `mysqldump --set-gtid-purged=OFF`.

3.  **`CREATE DATABASE` / `USE` targeting a different schema name.** Check first:

    ```bash
    grep -nE '^(CREATE DATABASE|USE )' dump.sql | head
    ```

The two dynamic privileges a restore genuinely needs are `SET_USER_ID` and `SYSTEM_VARIABLES_ADMIN`, which is why `btadmin` with `ALL PRIVILEGES` was used rather than the application account.

### Target-side settings for the load window

```sql
SET GLOBAL innodb_flush_log_at_trx_commit = 2;
SET GLOBAL sync_binlog = 0;
SET GLOBAL innodb_buffer_pool_size = 4294967296;
```

Revert the first two afterwards — they trade durability for speed and are only acceptable during a load you can repeat. `--disable-redo-log` (MySQL 8.0.21+) is a further speedup but needs `INNODB_REDO_LOG_ENABLE`.

### Reading the log

```bash
tail -f /u01/backup/restore_VAPT.log
grep 'Progress' /u01/backup/restore_VAPT.log | tail -1
grep -iE '\[ERROR\]|failed' /u01/backup/restore_VAPT.log
```

"Progress N of 306 / Tables N of 244" is the accurate measure. The table count lags the file count because a table is not complete until its indexes are built.

A warning of the form `Warnings found during INSERT between lines: X and Y: (null)` means MySQL raised warnings that myloader could not retrieve the text for. With `sql_mode` including `STRICT_TRANS_TABLES` (the 8.4 default on this host), truncation and out-of-range values would **error**, not warn — so these are almost certainly deprecation warnings from restoring a 5.7/8.0-era dump into 8.4:

- `3719` — `'utf8'` is a deprecated alias for `utf8mb3`

- `1681` — integer display width deprecated (`int(11)`)

- `1287` — deprecated syntax

Note myloader sets session `sql_mode` from the dump's metadata, so the global value is not necessarily what was active during the load.

### Do not run row counts while the restore is in flight

`COUNT(*)` across 244 tables competes for IO and buffer pool with the load, returns meaningless partial numbers, and its shared metadata locks can stall the `ALTER TABLE ... ADD INDEX` statements that `--optimize-keys` issues. With `--purge-mode DROP`, a table named in a generated `UNION ALL` can also be dropped mid-statement, raising `ERROR 1146`.

Safe progress checks instead:

```bash
tail -f /u01/backup/restore_VAPT.log
du -sh /u01/mysql/data/staging_db
df -h /u01
```

```sql
SHOW PROCESSLIST;
SELECT * FROM sys.schema_table_lock_waits;
```

## 14. Keeping long jobs alive

A job started in the foreground of an SSH session receives `SIGHUP` and dies when the session ends — laptop sleeping, lid closing, network dropping or VPN reconnecting.

### The right way — start detached

```bash
sudo apt install -y tmux
tmux new -s restore
./rst_VAPT.sh
# detach: Ctrl+B then D
```

```bash
tmux attach -t restore
tmux ls
```

Or, if you do not need to watch it:

```bash
nohup ./rst_VAPT.sh > /u01/backup/rst_VAPT.out 2>&1 &
```

### Rescue — a job already running in the foreground

In the window where the script is running:

```bash
Ctrl+Z          # SIGTSTP: script and child freeze in place
bg              # SIGCONT: resume in background
disown -h %1    # shell will not send SIGHUP on exit
jobs
```

The pause is well under a second. MySQL connections stay open — `wait_timeout` defaults to 28800 seconds — and no transaction rolls back.

Verify from another session:

```bash
ps -o pid,stat,etime,cmd -p <PID>
```

`STAT` of `S` or `R` means running; `Sl` means sleeping and multi-threaded, which is normal. `T` means stopped — resume with `kill -CONT <PID>`.

### Diagnosing which window holds the job

```bash
pgrep -af myloader
ls -l /proc/<PID>/fd/1 /proc/<PID>/fd/2
tty
jobs
who
```

If `Ctrl+Z` does nothing, the job is already in the background — there is no foreground job to suspend, so run `disown -h %1` directly.

If `fd/1` points at a file, only `SIGHUP` is a risk. If it points at `/dev/pts/N`, the process can also take `EIO` when that pty is destroyed. On this host `--logfile` was set but the fds still pointed at `/dev/pts/1`; in practice stdout stays quiet when `--logfile` is in use, so `disown` was sufficient.

### Moving a running job into tmux

```bash
sudo apt install -y reptyr tmux
tmux new -s restore
sudo sysctl -w kernel.yama.ptrace_scope=0
reptyr <PID>
```

This reassigns the fds to a new pty and solves both problems. `reptyr` is unreliable against heavily multi-threaded processes and a failed attach can leave the process stopped — always check `STAT` immediately afterwards.

### Client-side settings

Windows, from an elevated prompt:

```bat
powercfg /setacvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0
powercfg /setdcvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0
powercfg /change standby-timeout-ac 0
powercfg /change standby-timeout-dc 0
powercfg /setactive SCHEME_CURRENT
```

`LIDACTION 0` = do nothing on lid close (1 = sleep, 2 = hibernate, 3 = shut down); `ac` = plugged in, `dc` = battery.

SSH keepalives in `%USERPROFILE%\.ssh\config`:

```text
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 10
    TCPKeepAlive yes
```

Even with these, Modern Standby (S0ix) can drop the network. `tmux` on the server makes all of it irrelevant.

## 15. Verification queries

### Schema sizes

```sql
SET SESSION information_schema_stats_expiry = 0;

SELECT
    table_schema AS 'Database',
    ROUND(SUM(data_length + index_length) / 1024 / 1024, 2) AS 'Size (MB)'
FROM information_schema.tables
GROUP BY table_schema
ORDER BY 2 DESC;
```

Two things that bite here:

- `information_schema_stats_expiry` defaults to **86400** seconds, so sizes are a day-old cached snapshot and appear frozen during a restore. Setting it to `0` reads live values.

- `ORDER BY 'Size (MB)'` sorts by a **string literal** and does nothing. Use the ordinal, `ORDER BY 2 DESC`.

For live monitoring during a load, the filesystem cannot be stale:

```bash
watch -n 30 'du -sh /u01/mysql/data/staging_db; df -h /u01 | tail -1'
```

### Per-table sizes

```sql
SET SESSION information_schema_stats_expiry = 0;

SELECT
    table_name,
    table_rows,
    ROUND(data_length  / 1024 / 1024, 2) AS data_mb,
    ROUND(index_length / 1024 / 1024, 2) AS index_mb,
    ROUND(data_free    / 1024 / 1024, 2) AS free_mb,
    ROUND((data_length + index_length) / 1024 / 1024, 2) AS total_mb
FROM information_schema.tables
WHERE table_schema = 'staging_db'
  AND table_type   = 'BASE TABLE'
ORDER BY (data_length + index_length) DESC;
```

The per-table sum matches the schema-level figure exactly, but **not** the on-disk directory size. The gap comes from `data_free` (free pages inside each `.ibd`), FULLTEXT auxiliary tables, undo tablespaces, redo log, `ibdata1` and binary logs — and because these are sampled InnoDB estimates, not exact byte counts. Refresh with `ANALYZE TABLE`. For capacity planning use `du`.

### Table, index and object counts

```sql
SET SESSION information_schema_stats_expiry = 0;

SELECT
    (SELECT COUNT(*) FROM information_schema.tables
      WHERE table_schema = 'staging_db' AND table_type = 'BASE TABLE')        AS tables,
    (SELECT COUNT(*) FROM information_schema.views
      WHERE table_schema = 'staging_db')                                      AS views,
    (SELECT COUNT(DISTINCT table_name, index_name) FROM information_schema.statistics
      WHERE table_schema = 'staging_db')                                      AS indexes_all,
    (SELECT COUNT(DISTINCT table_name, index_name) FROM information_schema.statistics
      WHERE table_schema = 'staging_db' AND index_name <> 'PRIMARY')          AS secondary_indexes,
    (SELECT COUNT(*) FROM information_schema.routines
      WHERE routine_schema = 'staging_db')                                    AS routines,
    (SELECT COUNT(*) FROM information_schema.triggers
      WHERE trigger_schema = 'staging_db')                                    AS triggers;
```

`COUNT(DISTINCT table_name, index_name)` is essential — `information_schema.statistics` holds one row per *column* per index, so a plain `COUNT(*)` over-reports composite indexes.

### Exact row counts for every table

`information_schema.tables.table_rows` is an InnoDB estimate and can be off by ±50%. For exact counts, generate a `UNION ALL` dynamically:

```sql
SET SESSION group_concat_max_len = 1024 * 1024;

SELECT GROUP_CONCAT(
         CONCAT("SELECT '", table_name, "' AS tbl, COUNT(*) AS rows_exact FROM `",
                table_schema, "`.`", table_name, "`")
         SEPARATOR ' UNION ALL '
       )
  INTO @sql
FROM information_schema.tables
WHERE table_schema = 'staging_db'
  AND table_type   = 'BASE TABLE';

SET @sql = CONCAT(@sql, ' ORDER BY rows_exact DESC');

PREPARE s FROM @sql;
EXECUTE s;
DEALLOCATE PREPARE s;
```

`group_concat_max_len` defaults to **1024 bytes**. With 244 tables the generated SQL is far longer and would be silently truncated into invalid SQL — raising it first is the step people miss. `SELECT @sql;` shows the generated statement; `EXECUTE s;` produces the result set.

### Source vs target comparison

The strongest verification of a migration — stronger than comparing sizes, which legitimately differ after a reload:

```bash
mysql --login-path=staging -N -B -e \
  "SELECT table_name FROM information_schema.tables
    WHERE table_schema='staging_db' AND table_type='BASE TABLE' ORDER BY table_name" \
| while read -r t; do
    c=$(mysql --login-path=staging -N -B -e "SELECT COUNT(*) FROM \`staging_db\`.\`$t\`")
    printf '%s\t%s\n' "$t" "$c"
  done | tee /u01/backup/counts_target.txt

diff <(sort /u01/backup/counts_source.txt) <(sort /u01/backup/counts_target.txt)
```

Empty `diff` output means the restore is complete and exact.

## 16. Gotchas

### MySQL Workbench does not work with 8.4

Workbench crashes when connecting to an 8.4 server. This is a known, open defect, not a local misconfiguration — Oracle's manual states Workbench may connect to 8.4 and higher but some features may not function, and Workbench itself reports "Incompatible/non-standard server version or connection protocol detected", since it is developed and tested for 5.6, 5.7 and 8.0 only. No 8.4 release of Workbench exists, so upgrading does not help.

The mechanism: Workbench runs a fixed set of metadata queries on connect. MySQL 8.4 removed or renamed system variables, replication syntax and the `mysql_native_password` plugin, so columns Workbench expects are absent, and it reads them without checking — `MySQL_ResultSet::isNull: invalid value of 'columnLabel'` is an unhandled exception in the C++ layer, which kills the process. Which query kills it varies by what you clicked, which is why "Test Connection" can succeed and opening the connection still crashes.

Use instead:

| Tool | Notes |
|----|----|
| MySQL Shell (`mysqlsh`) | Oracle's supported 8.4 client; already in the repo (`sudo apt install -y mysql-shell`). Also provides `util.dumpSchemas()` / `util.loadDump()`. |
| DBeaver | Free, cross-platform; closest replacement for the Workbench workflow. |
| HeidiSQL | Lightweight Windows GUI. |

### `information_schema` statistics are cached

Sizes and row estimates come from a cache that expires after `information_schema_stats_expiry` seconds, default 86400. They will not move during a restore. `SET SESSION information_schema_stats_expiry = 0;` reads live values.

### `ORDER BY 'column name'` silently does nothing

Quoting a column alias in `ORDER BY` sorts by a string literal. Use the ordinal position.

### The `mysql` system account

```bash
getent passwd mysql
# mysql:x:110:114:MySQL Server,,,:/var/lib/mysql:/bin/false
```

Field 7 is `/bin/false`, so `su - mysql` exits immediately and returns to the root prompt no matter what. Do **not** give it a password or a login shell — a service account with either is a standard audit finding. Use `sudo -u mysql <command>` instead, which bypasses the login shell entirely:

```bash
sudo -u mysql bash
sudo -u mysql ls -la /u01/mysql/data
sudo -u mysql mysqld --verbose --help 2>/dev/null | grep '^datadir '
```

If a password was set by mistake, lock it again: `sudo passwd -l mysql` (prepends `!` to the hash so it can never match), then confirm with `sudo passwd -S mysql` showing `L`.

The `su: warning: cannot change directory to /var/lib/mysql` message after the datadir move is cosmetic — the home-directory field in `/etc/passwd` still points at the old path. `mysqld` never uses it. Fix with `sudo usermod -d /u01/mysql/data mysql` if the warning is annoying; this only rewrites the field, it moves no files.

### Ownership split

| Path | Owner | Why |
|----|----|----|
| `/etc/mysql/**` | `root:root` | Config; `mysqld` reads it before dropping privileges |
| `/u01/mysql/data` | `mysql:mysql`, `750` | Datadir; written as the `mysql` user |
| `/var/run/mysqld/` | `mysql:mysql` | Socket and pid |

### `mysql_secure_installation` is largely redundant on 8.4

A fresh install from Oracle's packages creates no anonymous users, no `test` database, and `root` only as `root@localhost`. The one thing the script still adds is the password-validation component. Verify directly instead:

```sql
SELECT user, host FROM mysql.user WHERE user = '';
SHOW DATABASES LIKE 'test';
SELECT * FROM mysql.component;
```

```sql
INSTALL COMPONENT 'file://component_validate_password';
SHOW VARIABLES LIKE 'validate_password%';
```

## 17. Outstanding items

- [ ] **Tuning.** The instance still runs on compiled defaults, which will distort anything benchmarked against this box. On 8 GB RAM:

```ini
innodb_buffer_pool_size    = 4G        # currently 128M
innodb_redo_log_capacity   = 1G        # currently 100M
binlog_expire_logs_seconds = 604800    # currently 30 days, on a 63 GB volume
max_connections            = 300       # currently 151
innodb_flush_method        = O_DIRECT
```

The 128M buffer pool is the one not to leave sitting. Match these to whatever Browntape production runs, so stage does not diverge and plan comparisons stay meaningful.

- [ ] **Confirm binlog placement.** Binary logs currently live inside `/u01/mysql/data` alongside the data. Fine for stage; production usually separates them for both IO and recovery reasons.

- [ ] **Disable `mysqlx`** if nothing uses the X protocol — `mysqlx = 0` in `mysqld.cnf` closes port 33060, one less listener on a box reachable from `'%'`.

- [ ] **Scope the NSG.** Accounts are created with host `'%'`, so the NSG is the sole network control in front of port 3306. Confirm its source range is the app subnet and not `Internet`, especially while the instance answers on a public IP.

- [ ] **Rotate credentials.** The `btadmin` and `staging_db_user` passwords used during this build passed through a chat transcript. Rotate before this host is treated as anything but scratch:

```bash
openssl rand -base64 24
```

```sql
ALTER USER 'btadmin'@'%' IDENTIFIED BY '<new>';
```

Or drop `btadmin` entirely if it was only needed for this restore.

- [ ] **Run the source vs target row-count diff** (section 15) now the restore has finished.

- [ ] **Capture this as a template or role.** Four files plus the storage steps constitute the whole baseline: `/etc/mysql/mysql.conf.d/mysqld.cnf`, `/etc/apparmor.d/tunables/alias`, `/etc/logrotate.d/mysql`, and the `/u01` fstab entry. Worth building into a template VM like the PostgreSQL 17 one, or an Ansible role, rather than retyping on the next node.
