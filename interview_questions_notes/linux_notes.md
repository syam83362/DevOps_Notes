# Linux Interview Preparation Notes

## 1. What is open-source software?

Open-source software provides publicly accessible source code that people can study, modify, and redistribute under the project's license.

Examples include Ubuntu, Fedora, Debian, and Arch Linux.

**Key point:** Open source does not automatically mean free of cost or free of licenses; it means the source code is available under an approved license.

## 2. What is the Linux kernel?

The kernel is the core of the operating system. It sits between applications and hardware and manages:

- Processes and scheduling
- Memory
- Device drivers
- File systems
- Networking
- Security and system calls

Strictly speaking, Linux is the kernel. A Linux distribution combines the kernel with tools, libraries, package management, and a desktop or server environment.

## 3. Why is Linux considered secure?

- Regular users do not normally run as `root`.
- File permissions and ownership restrict access.
- Open-source code can be reviewed and patched by many developers.
- Security mechanisms such as SELinux or AppArmor provide mandatory access control.
- The firewall limits incoming and outgoing network traffic.
- Package repositories allow verified and tracked software updates.

```bash
sudo apt update && sudo apt upgrade -y       # Debian/Ubuntu
sudo dnf update -y                            # RHEL/Fedora
```

For server hardening:

- Install security updates.
- Disable direct SSH login as `root`.
- Use SSH key authentication.
- Restrict open ports with a firewall.
- Use SELinux or AppArmor.
- Reduce running services and use least-privilege accounts.

## 4. What happens during the Linux boot process?

1. **BIOS/UEFI:** Performs hardware checks and locates a bootable device.
2. **Bootloader:** GRUB loads the selected kernel and initramfs.
3. **Kernel:** Initializes hardware, memory, drivers, and the root file system.
4. **Initramfs:** Provides temporary drivers needed to mount the real root file system.
5. **systemd:** Runs as PID 1 and starts services based on a target.
6. **Login:** The system reaches a terminal or graphical login.

**Memory line:** `BIOS/UEFI -> GRUB -> Kernel -> initramfs -> systemd -> Login`

Useful troubleshooting commands:

```bash
systemd-analyze
systemd-analyze blame
journalctl -b
journalctl -b -p err
```

## 5. What are runlevels and systemd targets?

Runlevels belong to the older SysV init system. Modern distributions usually use systemd targets.

| Runlevel | systemd target | Purpose |
|---|---|---|
| 0 | `poweroff.target` | Shut down |
| 1 | `rescue.target` | Single-user rescue mode |
| 3 | `multi-user.target` | Command line with networking |
| 5 | `graphical.target` | Graphical interface |
| 6 | `reboot.target` | Restart |

```bash
systemctl get-default
sudo systemctl set-default multi-user.target
sudo systemctl isolate multi-user.target
sudo systemctl isolate rescue.target
```

Runlevels 2 and 4 are distribution-dependent.

## 6. Difference between `su` and `sudo`

| Command | Purpose |
|---|---|
| `su - username` | Start a login shell as another user |
| `su username` | Switch users without loading a full login environment |
| `sudo command` | Run one command with elevated privileges |
| `sudo -i` | Start a root login shell |

```bash
sudo su -
sudo su
sudo -i
sudo whoami
```

`sudo su -` and `sudo -i` load the root environment. `sudo -i` is generally the clearer option. For normal work, prefer `sudo command` instead of keeping a root shell open.

## 7. What is a shell?

A shell reads commands, executes programs, and provides scripting features. Bash is the default shell on many Linux distributions.

```bash
echo $SHELL
ps -p $$
chsh -l
```

`echo $SHELL` shows the user's configured login shell. `ps -p $$` shows the shell currently running in that session.

Common shells include Bash, Zsh, Fish, Dash, and KornShell.

## 8. What is a Linux file system?

A file system determines how files and directories are stored and organized on a disk. Linux presents disks and partitions inside one directory tree beginning at `/`; it does not use drive letters such as `C:` or `D:`.

Common file system types include ext4, XFS, Btrfs, and ZFS.

Important directories:

| Directory | Purpose |
|---|---|
| `/` | Root of the file system |
| `/bin`, `/usr/bin` | User commands |
| `/etc` | System configuration |
| `/home` | Regular user home directories |
| `/var` | Variable data such as logs |
| `/tmp` | Temporary files |
| `/opt` | Optional application software |
| `/mnt`, `/media` | Temporary or removable mounts |

```bash
df -hT
findmnt
```

An inode stores file metadata and data pointers, including permissions and ownership. It does not store the file name.

## 9. How do you view a file page by page?

```bash
less /var/log/syslog
more /var/log/syslog
cat /var/log/syslog
```

Use `less` for large files. Press `q` to quit, `/text` to search, and `n` for the next match.

## 10. How do you list local users?

Local account records are stored in `/etc/passwd`:

```bash
cat /etc/passwd
getent passwd
cut -d: -f1 /etc/passwd
```

Password hashes are not normally stored in `/etc/passwd`; they are stored in `/etc/shadow`.

## 11. How do you check disk space?

```bash
df -h
df -hT
df -i
du -sh /path
```

`df` checks file system capacity and inode usage. `du` checks disk usage for files and directories.

## 12. What are Linux file permissions?

Each file or directory has owner, group, and other permissions:

| Permission | Symbol | Numeric value |
|---|---:|---:|
| Read | `r` | 4 |
| Write | `w` | 2 |
| Execute | `x` | 1 |

Example:

```text
-rwxr-xr--
```

- Owner: `rwx`
- Group: `r-x`
- Others: `r--`
- Numeric form: `754`

Directory permissions differ slightly: `r` lists names, `w` creates or removes entries, and `x` allows entering or accessing entries.

```bash
ls -l
chmod 754 script.sh
chown user:group filename
```

## 13. What is `umask`?

`umask` controls default permissions for newly created files and directories.

```bash
umask
umask 027
```

With a `022` umask:

- Regular files are usually created as `644`.
- Directories are usually created as `755`.

Add `-S` to display the symbolic result:

```bash
umask -S
```

## 14. How do you modify an existing user account?

```bash
sudo usermod -aG docker ubuntu
sudo usermod -d /new/home -m username
sudo usermod -L username
sudo usermod -U username
```

- `-aG` appends the user to one or more supplementary groups.
- `-d -m` changes the home directory and moves its contents.
- `-L` locks the password.
- `-U` unlocks it.

Additional user-management commands:

```bash
id username
groups username
sudo passwd username
sudo useradd -m username
sudo userdel -r username
```

## 15. How do you copy, move, rename, and switch directories?

```bash
cp file.txt destination/
cp -r source_directory destination_directory
mv old_name new_name
mv source_directory destination_directory
cd /var/log
su - username
```

`cp -r` copies directories recursively. `mv` does not require `-r`.

Useful group and help commands:

```bash
getent group groupname
grep '^groupname:' /etc/group
usermod --help
man command
```

## 16. How do you check open and listening ports?

```bash
sudo ss -tulnp
sudo ss -tlnp
sudo lsof -i
sudo lsof -i :80
```

Modern systems generally use `ss`; `netstat -tulnp` is a common older alternative.

```bash
sudo netstat -tulnp
```

To determine whether a remote port is reachable:

```bash
nc -vz server.example.com 443
telnet server.example.com 22
```

Do not use network scanning on systems without authorization.

## 17. Where are Linux log files stored?

Most system logs are stored under `/var/log`.

Common locations:

```text
/var/log/syslog       # Debian/Ubuntu system log
/var/log/messages     # RHEL-family system log
/var/log/auth.log     # Debian/Ubuntu authentication log
/var/log/secure       # RHEL-family authentication log
/var/log/dmesg        # Kernel boot and hardware messages
```

The most portable modern command for systemd logs is:

```bash
journalctl
journalctl -u nginx
journalctl -f
journalctl -b
```

## 18. How do you troubleshoot high CPU, memory, disk, or network usage?

Start with a broad view:

```bash
uptime
top
htop
nproc
free -h
vmstat 1
df -h
df -i
iostat -x 1
ss -s
```

For disk usage:

```bash
du -sh /* 2>/dev/null | sort -rh | head
```

For slow or stuck I/O, process states and kernel logs can help:

```bash
ps aux
ps -eo pid,state,pcpu,pmem,comm
dmesg
journalctl -p err
```

Compare load average with CPU count using `nproc`. High load with idle CPUs often indicates processes waiting on I/O or network resources.

## 19. How do you investigate a slow system?

1. Ask what is slow, since when, and what changed.
2. Check overall load with `uptime`.
3. Check CPU and process usage with `top` or `htop`.
4. Check memory and swap with `free -h` and `vmstat 1`.
5. Check disk capacity and inode exhaustion with `df -h` and `df -i`.
6. Check disk latency and saturation with `iostat -x 1`.
7. Check network connections and traffic.
8. Check recent logs with `journalctl -b -p err` and `dmesg`.

Fix the cause of the resource pressure rather than repeatedly restarting the service.

## 20. How do you schedule a script with cron?

Edit the current user's schedule:

```bash
crontab -e
```

Run a script every day at 23:00:

```cron
0 23 * * * /opt/scripts/backup.sh
```

Cron fields:

```text
minute hour day-of-month month day-of-week command
```

Examples:

```cron
*/5 * * * * /opt/scripts/check.sh
0 2 * * 1 /opt/scripts/weekly.sh
```

Use absolute paths and redirect output for important jobs:

```cron
0 23 * * * /opt/scripts/backup.sh >> /var/log/backup.log 2>&1
```

System-wide cron jobs may be placed in `/etc/crontab` or `/etc/cron.d/`.

## 21. How do you check whether a remote server is reachable?

```bash
ping server.example.com
ping -c 5 192.168.1.10
```

Ping tests basic network reachability and may be blocked by a firewall. For application reachability, test the required port:

```bash
nc -vz server.example.com 443
```

## 22. How do you troubleshoot file-access permissions?

1. Check ownership and mode:

   ```bash
   ls -l filename
   namei -l /path/to/file
   ```

2. Check the user's identity and groups:

   ```bash
   id username
   ```

3. Check ACLs and security contexts if normal permissions are not sufficient:

   ```bash
   getfacl filename
   ls -Z filename
   ```

4. Apply the smallest required change:

   ```bash
   chmod 640 filename
   chown app:app filename
   ```

## 23. How do you change file or directory ownership?

```bash
sudo chown newuser:newgroup filename
sudo chown -R newuser:newgroup directory
sudo chgrp newgroup filename
```

`-R` applies the change recursively.

## 24. How do you troubleshoot low disk space?

```bash
df -h
df -ih
du -sh /var/* 2>/dev/null | sort -rh | head
du -sh /path/* 2>/dev/null | sort -rh | head
```

Identify the largest directories and which file system they belong to. Archive or delete only known unnecessary data, rotate old logs, and ensure services can continue writing. Do not delete files just to make more space without understanding their purpose.

## 25. How do you give a user sudo access?

The preferred method is to add the user to the distribution's privileged group:

```bash
sudo usermod -aG sudo username       # Debian/Ubuntu
sudo usermod -aG wheel username      # Many RHEL-family systems
```

For a custom rule, edit sudo configuration only with `visudo`:

```bash
sudo visudo
```

Example rule:

```text
username ALL=(ALL:ALL) ALL
```

Test access with `sudo -l` and `sudo whoami`. Avoid granting `NOPASSWD: ALL` unless it is strictly required.

## 26. How do you delete files and directories?

```bash
rm file.txt
rm -i file.txt
rm -r directory
rm -rf directory
```

Avoid `rm -rf` in scripts unless the exact path has been validated. It does not protect against typos or variables that become empty.

## 27. How do you move or rename files and directories?

```bash
mv oldname.txt newname.txt
mv file.txt /target/directory/
mv old_directory new_directory
```

The `-r` option is used with `cp`, not with `mv`.

## 28. What does `chmod 755` mean?

```text
Owner: 7 = rwx
Group: 5 = r-x
Others: 5 = r-x
```

```bash
chmod 755 script.sh
chmod 755 directory
```

It is common for executable scripts and directories. A script also needs `x` to run directly.

## 29. What is `sed`?

`sed` is a stream editor for filtering and transforming text.

Print a substitute without changing the file:

```bash
sed 's/dev/prod/g' app.conf
```

Edit in place and keep a backup:

```bash
sed -i.bak 's/dev/prod/g' app.conf
```

Delete comment lines from output:

```bash
sed '/^#/d' app.conf
```

Use `awk` when processing structured text by columns.

## 30. Where are local user passwords stored?

Encrypted password hashes are stored in `/etc/shadow`. Only privileged users can normally read this file.

```bash
sudo getent shadow username
sudo passwd -S username
```

Modern systems use strong password hash formats, and the exact format depends on configuration.

## 31. How do you lock or unlock a user account?

```bash
sudo usermod -L username
sudo usermod -U username
sudo passwd -l username
sudo passwd -u username
```

Confirm the result:

```bash
sudo passwd -S username
```

Locking a password is not always the same as preventing every authentication method. SSH keys or another account can still grant access unless explicitly restricted.

## 32. What is the sticky bit?

The sticky bit prevents users from deleting or renaming another user's files inside a shared directory. The file owner, directory owner, or root may remove entries.

```bash
sudo chmod 1777 /shared
ls -ld /shared
```

The trailing `t` in `drwxrwxrwt` indicates the sticky bit.

Other special permissions:

- **SUID:** Executes a file with the file owner's effective privileges.
- **SGID:** Executes with the file's group; on directories, new files may inherit the directory group.

```bash
chmod u+s file
chmod g+s directory
chmod +t directory
```

Use special permissions only when required because they increase the impact of privilege mistakes.

## 33. How do you find the process using a port?

```bash
sudo ss -tulpn | grep ':80 '
sudo lsof -i :80
sudo fuser -v 80/tcp
```

After identifying the PID:

```bash
ps -fp PID
sudo kill PID
```

Stop the service with `systemctl` when possible instead of using a kill command blindly:

```bash
sudo systemctl stop servicename
```

## 34. How do you mount a file system?

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
mount | grep /mnt/data
```

Use the device label or UUID to avoid incorrect matching after a reboot:

```bash
lsblk -f
sudo mount UUID=... /mnt/data
```

Unmount before removing or rebooting:

```bash
sudo umount /mnt/data
```

## 35. How do you check disk usage for a directory?

```bash
du -sh /var/log
du -h --max-depth=1 /var | sort -h
```

## 36. Where are permanent mounts configured?

Permanent mounts are configured in `/etc/fstab`.

Example:

```fstab
/dev/disk/by-uuid/1234-ABCD  /mnt/data  ext4  defaults,nofail  0  2
```

Validate and test it:

```bash
sudo findmnt --verify
sudo mount -a
```

Always verify `/etc/fstab` carefully. A bad entry can prevent a successful reboot.

## 37. How do you search for errors in a log file?

```bash
grep -iE 'error|failed|failure|fatal' /var/log/syslog
journalctl -p err
journalctl -u nginx --since "1 hour ago"
journalctl -k
```

Tail and follow a log:

```bash
tail -n 100 /var/log/syslog
tail -f /var/log/syslog
journalctl -f
```

## 38. How do you secure SSH access?

- Disable direct root login.
- Use SSH keys and a passphrase.
- Disable password authentication when key authentication is fully tested.
- Restrict SSH by firewall and network policy.
- Use `AllowUsers` or `AllowGroups` when appropriate.
- Enable brute-force protection.
- Keep SSH and the OS updated.

Example `/etc/ssh/sshd_config` settings:

```text
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

Test and reload:

```bash
sudo sshd -t
sudo systemctl reload sshd
```

Do not change the SSH port as the primary security measure. Changing it only reduces automated noise and can complicate troubleshooting.

## 39. Where are authentication logs stored?

- Debian/Ubuntu: `/var/log/auth.log`
- RHEL/Fedora/CentOS: `/var/log/secure`
- systemd systems: `journalctl`

```bash
journalctl _COMM=sshd
journalctl -u ssh
grep -i 'failed\|accepted' /var/log/auth.log
```

## 40. How do you check files opened by a process?

```bash
lsof -p PID
lsof -c nginx
lsof /path/to/file
```

To find a deleted file that is still consuming disk:

```bash
lsof +L1
```

## 41. Where are DNS name servers configured?

On traditional systems:

```text
/etc/resolv.conf
```

On systemd-based systems, the effective resolver may be managed by:

```bash
resolvectl status
systemctl status systemd-resolved
```

NetworkManager, DHCP, and cloud-init may manage DNS configuration automatically.

## 42. Why use `-r` with `userdel`?

`userdel -r username` removes the user account and attempts to remove the user's home directory and mail spool.

For safer cleanup:

```bash
sudo userdel -r username
sudo find / -nouser -o -nogroup 2>/dev/null
```

First check running processes and owned files:

```bash
ps -u username
sudo find / -xdev -user username
```

## 43. How do you monitor live system logs?

```bash
tail -f /var/log/syslog
journalctl -f
journalctl -u nginx -f
```

For a systemd service, also use:

```bash
sudo systemctl status nginx
sudo journalctl -u nginx -b
```

## 44. How do you find files and content?

Find files by name:

```bash
find / -name "*.log"
find /var/log -type f -mtime -7
```

Find text inside files:

```bash
grep -R "search_text" /etc
rg "search_text" /path
```

Use `grep` for broad compatibility and `rg` for faster recursive searching where it is installed.

## 45. How do you check service and process status?

```bash
sudo systemctl status nginx
sudo systemctl is-active nginx
sudo systemctl is-enabled nginx
sudo systemctl restart nginx
sudo systemctl stop nginx
sudo systemctl start nginx
```

Check logs for a failed service:

```bash
sudo journalctl -u nginx
sudo journalctl -u nginx -n 100
sudo systemctl --failed
```
