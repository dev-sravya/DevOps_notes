# Linux Introduction

## What is Linux?
- **Linux** is an open-source, Unix-like operating system kernel.
- Created by **Linus Torvalds** in 1991.
- Used to build complete operating systems (distros) like **Ubuntu, CentOS, Fedora, Red Hat, Kali** etc.
- Runs on servers, desktops, mobile devices (Android), embedded systems.

---

## Key Features of Linux
- **Open Source** → Free to use, modify, and distribute.
- **Multi-user** → Multiple users can work at the same time.
- **Multitasking** → Runs multiple programs simultaneously.
- **Security** → Permission-based access (read, write, execute).
- **Portability** → Works on different hardware (PCs, servers, mobile).
- **Stability** → Rarely crashes, widely used in servers.

---

## Linux Architecture
1. **Kernel**  
   - Core of Linux.  
   - Handles hardware, memory, processes, and device drivers.  

2. **Shell**  
   - Interface between user and kernel.  
   - Takes commands from user and passes them to kernel.  
   - Examples: **bash, zsh, ksh**.  
3. **Daemons**
   - Background services   
4. **File System**  
   - Hierarchical structure (`/` root directory).  
   - Everything is treated as a file (devices, directories, processes).  

5. **Applications**  
   - Software and tools run on top of shell (editors, compilers, browsers).

---

## Advantages of Linux
- Free and open-source.  
- Secure and reliable.  
- Runs well on old hardware.  
- Widely used in servers, cloud, DevOps.  
- Huge community support.  

---

## Common Linux Distributions (distros)
- **Ubuntu** → Beginner friendly.  
- **CentOS / RHEL** → Server environment.  
- **Debian** → Stable, used for servers.  
- **Kali Linux** → Security & penetration testing.  
- **Fedora** → Latest features, community-driven.  

---

## Basic Linux Commands
- `pwd` → Show current working directory.  
- `ls` → List files and directories.  
- `cd` → Change directory.  
- `mkdir` → Create new directory.  
- `touch` → Create new empty file.  
- `cp` → Copy files/directories.  
- `mv` → Move or rename files.  
- `rm` → Remove files.  
- `cat` → View file content.  
- `man` → Manual/help for commands.  

---

## Commands used for
- `sudo -i`or `sudo su -`→ to get into the root user
- `sudo su`→ you'll get into root user but you cannot get into home directory(you will get into a particular folder)
- `exit`→ to logout from current user
- `clear` or `ctrl+L` → to clear the screen

## System Commands
- `uname` → name of the OS type
- `uname -r` → kernel version
- `uname -a` → full information of OS
- `uptime` → to know runtime of server
- `hostname` → to get system name
- `hostname _I` → to get the ip address
- `last reboot` → to know when the instance is lastly rebooted
- `ip addr or ip route or ifconfig` → to get the ip address
- `date` → to know date and time in UTC
- `timedatectl` → shows local time, universal time, RTC time, time zone that is being used at present
- `timedatectl set-timezone Asia/Kolkata` → to change timezone to IST
- `date +"%d"`→ shows current day of the month
- `date +"%m"`→ shows current month in number
- `date +"%y"`→ shows current year
- `date +"%H"`→ time in hours
- `date +"%M"`→ time in minutes
- `date +"%S"`→ time in seconds
- `date +"%D"`→ date in format (MM/DD/YYYY)
- `date +"%F"`→ date in format (YYYY/MM/DD)
- `date +"%A"`→ name of the week day
- `date +"%B"`→ name of month
- `whoami`→ shows in which user we logged in
- `who`or `w`→ default user
- `top`→ runtime of all processors and CPU consumption of them
- `ctrl+C`→ to get into root user after entering top command
- `history`→ previously used commands list

## Hardware Commands
# To know CPU Information
- `cat /proc/cpuinfo`→ shows cpu information
   - proc→processor(folder which contains processor related data)
   - cpuinfo→file which contains cpu information
- `lscpu`→ same as above to get cpu information
# To know RAM Information
- `cat /proc/meminfo`→ shows RAM information
   - meminfo→ file which contains memory information(RAM information)
- `free`→ used to get RAM info in KB
- `free -m`→ used to get RAM info in MB
- `free -g`→ used to get RAM info in GB
# To know Volume Information
- `fdisk -l`→ shows volume information(tells you what disks you have)
- `df -h`→ for volume information(tells you how those disks are being used)

## File Commands
- 