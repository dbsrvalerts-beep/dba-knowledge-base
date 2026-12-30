# Installing mydumper / myloader and the MySQL client on Ubuntu

Target: Ubuntu 24.04 LTS (Noble) / 22.04 LTS (Jammy). Run as a sudo-capable user.

---

## 1. What each piece is

| Tool | Package | Purpose |
|---|---|---|
| `mydumper` | `mydumper` | Parallel logical **backup** (multi-threaded, chunked, consistent) |
| `myloader` | `mydumper` (same package) | Parallel logical **restore** of a mydumper dump |
| `mysql` client | `mysql-client` (or vendor packages) | CLI to connect/run SQL; needed for role setup, checks, DDL |

`mydumper` and `myloader` ship together in the `mydumper` package.

---

## 2. Install the MySQL client

Three options — pick one.

### Option A — Ubuntu's client (simplest, usually fine)
```bash
sudo apt update
sudo apt install -y mysql-client
mysql --version
```
Ubuntu 24.04 ships a MySQL 8.0 client. It connects to 8.0 and 8.4 servers for normal work.

### Option B — Oracle's MySQL 8.4 LTS client (match an 8.4 server exactly)
Use this if you want the client version to match an 8.4 server (as on the staging box).
```bash
cd /tmp
wget https://dev.mysql.com/get/mysql-apt-config_0.8.34-1_all.deb
sudo dpkg -i mysql-apt-config_0.8.34-1_all.deb      # in the dialog, pick MySQL 8.4 LTS
sudo apt update
sudo apt install -y mysql-community-client
mysql --version                                      # expect 8.4.x
```
Gate check (should show 8.4 from repo.mysql.com):
```bash
apt-cache policy mysql-community-client
```

### Option C — MariaDB client (works against MySQL too)
```bash
sudo apt install -y mariadb-client
```
Fine for basic connectivity; prefer Option A/B when working with MySQL-specific features.

---

## 3. Install mydumper / myloader

### Option A — From Ubuntu repos (quick, older version)
```bash
sudo apt update
sudo apt install -y mydumper
mydumper --version
myloader --version
```
Caveat: the distro version can lag behind upstream. For a large 34 GB-class restore, prefer the latest release (Option B) for performance flags and bug fixes.

### Option B — Latest release from GitHub (.deb) — recommended for migrations
```bash
# 1. find the latest release tag at https://github.com/mydumper/mydumper/releases
#    then download the .deb matching your Ubuntu codename (noble / jammy)

cd /tmp
# example (replace VERSION and codename with the current ones):
wget https://github.com/mydumper/mydumper/releases/download/v0.17.1-1/mydumper_0.17.1-1.noble_amd64.deb

# 2. install it (apt resolves dependencies automatically)
sudo apt install -y ./mydumper_0.17.1-1.noble_amd64.deb

# 3. verify
mydumper --version
myloader --version
```
If `apt install ./file.deb` complains about dependencies on an older Ubuntu, fix with:
```bash
sudo dpkg -i ./mydumper_*.deb || sudo apt --fix-broken install -y
```

### Dependencies (usually auto-installed)
mydumper needs these shared libs; apt pulls them in, but to install by hand:
```bash
sudo apt install -y libglib2.0-0 libpcre3 zlib1g libatomic1 libzstd1 libmysqlclient21
```

---

## 4. Verify the install

```bash
mysql --version
mydumper --version
myloader --version
which mydumper myloader mysql
```
Expected: version lines print, binaries resolve under `/usr/bin/`.

Quick connectivity test to a server:
```bash
mysql -h <host> -u <user> -p -e "SELECT VERSION();"
```

---

## 5. Credentials file (keep passwords out of the command line)

Create a defaults file so the password never appears in `ps` or shell history:
```bash
cat > /etc/mydumper.cnf <<'EOF'
[client]
host=<host>
user=<user>
password=<password>
EOF
chmod 600 /etc/mydumper.cnf
chown <you>:<you> /etc/mydumper.cnf
```
Then pass `--defaults-file=/etc/mydumper.cnf` to both mydumper and myloader.

---

## 6. Smoke test — dump and restore a small DB

```bash
# dump one schema with 2 threads into a directory
mydumper \
  --defaults-file=/etc/mydumper.cnf \
  --database=testdb \
  --outputdir=/tmp/testdump \
  --threads=2 \
  --compress --build-empty-files --verbose=3

# restore it into a target server
myloader \
  --defaults-file=/etc/mydumper.cnf \
  --directory=/tmp/testdump \
  --threads=2 \
  --overwrite-tables --verbose=3
```

---

## 7. Common flags (reference)

### mydumper (backup)
| Flag | Meaning |
|---|---|
| `--database=NAME` | Dump one schema (repeatable, or `--regex`) |
| `--threads=N` | Parallel worker threads |
| `--rows=N` | Chunk a table every N rows (parallel per-table) |
| `--chunk-filesize=MB` | Split output files by size |
| `--compress` | Compress output files |
| `--build-empty-files` | Create files even for empty tables |
| `--trx-tables` | Treat tables as transactional (consistent snapshot) |
| `--long-query-guard=SEC` | Abort/kill-long-queries threshold |
| `--outputdir=DIR` | Where the dump goes |
| `--logfile=FILE` | Write progress log |

### myloader (restore)
| Flag | Meaning |
|---|---|
| `--directory=DIR` | The mydumper dump directory |
| `--threads=N` | Parallel apply threads |
| `--overwrite-tables` | DROP + recreate before loading |
| `--innodb-optimize-keys` | Build secondary indexes after data load (faster) |
| `--max-threads-per-table=N` | Parallelism within one big table |
| `--queries-per-transaction=N` | Batch size per transaction |
| `--source-data=0` | Ignore binlog coordinates on load |
| `--logfile=FILE` | Write progress log |

---

## 8. Notes for a large restore (34 GB-class)

- Run under `tmux` so a disconnect doesn't kill the job:
  ```bash
  tmux new -s restore
  myloader --defaults-file=/etc/mydumper.cnf --directory=/u01/backup/dump \
    --threads=8 --innodb-optimize-keys --overwrite-tables \
    --logfile=/u01/backup/restore.log --verbose=3
  ```
- Use the **private IP** of the target, not a public IP, so the data doesn't cross the internet.
- Watch target-side resources during the load: disk free on the datadir volume, `innodb_buffer_pool_size`, and the server error log.
- myloader logs a lost connection as `[WARNING] ... ERROR 2013`, not `[ERROR]` — grep for `2013` and `FAILED`, not just `ERROR`, when checking the log.

---

## 9. Uninstall / upgrade

```bash
# remove
sudo apt remove -y mydumper

# upgrade: install the newer .deb over the old one
sudo apt install -y ./mydumper_<newver>.deb
```

---

## 10. Quick checklist

```
☐ sudo apt update
☐ install mysql client   (apt mysql-client, or Oracle 8.4 repo)
☐ install mydumper       (apt, or latest .deb from GitHub)
☐ mydumper --version / myloader --version / mysql --version
☐ create /etc/mydumper.cnf, chmod 600
☐ smoke test: dump + restore a small schema
☐ for big jobs: tmux + private IP + logfile
```
