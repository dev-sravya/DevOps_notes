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

## Commands used basic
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
### To know CPU Information
- `cat /proc/cpuinfo`→ shows cpu information
   - proc→processor(folder which contains processor related data)
   - cpuinfo→file which contains cpu information
- `lscpu`→ same as above to get cpu information
### To know RAM Information
- `cat /proc/meminfo`→ shows RAM information
   - meminfo→ file which contains memory information(RAM information)
- `free`→ used to get RAM info in KB
- `free -m`→ used to get RAM info in MB
- `free -g`→ used to get RAM info in GB
### To know Volume Information
- `fdisk -l`→ shows volume information(tells you what disks you have)
- `df -h`→ for volume information(tells you how those disks are being used)

## File Commands

### File Creation
- `touch`→ to create a file
    - syntax : `touch filename`
- `ll`→ to check the list of files/folders(in long list)
- `ls`→ to check the list of files/folders(in short list)
    ↪ difference between `ll` & `ls`
        `ll`→ full information about file
        `ls`→ only file names

» To create Multiple files
    `touch file1 file2 file3`

» To create files in serial form
    `touch file{1..7}`      (double dots only)

» To remove files(rm)
    `rm filename` -->with permission
    `rm -f filename` -->removes file without permission

» To remove multiple files at a time
    `rm file1 file2 file3`
    
» To remove files in series
    `rm -f file{2..5}`

» To remove all files
    `rm -f *`

» To remove files of similar name in series
    `rm -f filename*`

### Folder Creation
- `mkdir`→ used to create a directory
      syntax: `mkdir foldername`

» To create multiple folders at a time
    `mkdir folder1 folder2 folder3`

» To create folder in series
    `mkdir folder{1..5}`

» To remove folder
    `rmdir foldername` (removes only empty directories)

» To remove a directory that has files and folders
    `rm -rf foldername`

» To remove multiple folders at a time
    `rmdir folder1 folder2 folder3`

» To remove multiple folders in series
    `rmdir folder{2..7}`

» To remove all folders
    `rmdir *`
↪ `rmdir` doesn't ask permission for folder removal

» To remove all folders or files or both at a time
    
- `rm -f *`→ removal of all files

- `rmdir *`→ removal of all folders
    
- `rm -rf *`→ removal of both folders & files

[Usually when we give `ll` command, the file list will be in alphabetical order format. So to get the file list in "newly created first" format (the same command works with ls also)
               ll -t → used to get latest files at the top    
               ll -r → reverse alphabetical order of file list    
               ll -a → all files including hidden files]    
               (To create hidden files→ `touch .filename`)

#### Cat Command

- `cat filename`→ to read data in a file    
- `cat>filename`→ to insert data in a file    
         ↪`ctrl+d`→ used to save data and go to root user    
- `cat>>filename`→ to add more data in an existing file    
- `cp sourcefile destinationfile`→ to copy data from one file to another file    
         ↪But if we use the above command, the data present in the destination file will gets overwrite    
         →To avoid overwriting while copying we use cat command    
        `cat sourcefile>>destinationfile`    
- `mv sourcefile destinationfile`→ To move data from one file to another file    
        ↪The above command is also used to "rename" the file

#### cd command

- `cd`→ change the directory    
    ↪also we will go to root directory if file name is not given    
- `cd -`→ to go to the last used folder    
- `cd ..`→ one step back from one folder to another folder    
- `cd ../..`→ two folders back
- `cd../../..`→ three folders back

#### Other useful commands

- `cp filename foldername`→ to copy a file into a folder    
- `mv filename foldername`→ to move a file to a folder    
- `touch folder1/filename`→ To create a file into a folder by being in the root user or by not getting into the folder
- `mkdir folder1/folder2`→ creating folders into an existing folder
- `mkdir -p folder1/folder2/folder3`→ creating folders into a non-existing folder
     - p→ means parenting
     - here automatically folder1 will be created and remaining folders will also gets created
- `mkdir folder1/devops{1..10}`→ to create n number of folders in an existing folder
- `cat -n filename`→ to know how many lines of data is there in a file
- `wc filename`→ to know how many lines, words, characters in a file
    - wc→ word count
    - output: <lines> <words> <bytes> filename
    - `wc -l filename`→ no. of lines in a file
    - `wc -w filename`→ no. of words in a file
    - `wc -c filename`→ no. of characters in a file
- `tac filename`→ prints data in reverse order of lines
- `rev filename`→ the data itself is printed in reverse
- `cat file1 file2 file3`→ to get all files data at a time
- `cat -n file1 file2 file3`→ To get all files data a time with numbering
- `more file1 file2 file3`→ To get all files data by dividing data of each file
- `head filename`→ To print top 10 lines of data
- `tail filename`→ To print last 10 lines of data
- `sed -n 'n1,n2p' filename`→ To print between the lines data
    - n1 and n2 are the numbers from(n1) and to(n2) to print the data
  
  `By using cat command we can only read data and add more data but we cannot edit or erase any existing data. For editing we use (vim/vi) cammand or nano command`

  #### VIM EDITOR
  - used to edit the data in a file
  - we have 3 modes in vim editor
        1. Command Mode
        2. Insert  Mode
        3. Save & Quit Mode

1. *Command Mode*: This is the default mode in VIM editor. This mode is used to perform some actions like `copy,print,delete,undo and redo the data`

    - `gg`→ used to go to `first` line of a file
    - `G`→ used to go to `last` line of a file
    - `5gg`or`:5`→ used to go to `5th` line of a file
    - `A`→ To go to `end` of line
    - `I`→ To go to `start` of line
    - `O`→ To create a new line `above` cursor
    - `o`→ To create a new line `below` cursor
    - `:set number`→ used to set numbering to the data in a file
    - `:set nonumber`→ used to remove numbering to the data in a file
    - `yy`→ used to copy the entire line
    - `p`→ used to print the copied content
    - `5yy`→ used to copy 5 lines
    - `10p`→ printing the copied content 10 times
    - `u`→ undo data
    - `ctrl+r`→ redo data
    - `dd`→ delete the entire line
    - `4dd`→ deletes 4 lines
    - `/word` or `?word` → used to search for a word
    - `:%s/oldword/newword`→ To replace a word with another word in a line(only the first occurence)
    - `:%s/oldword/newword/g`→ To replace a word with another word in a line(replaces all the occurences)

2. *Insert Mode*: Used to insert data in a file
        To get into insert mode; press `i` and from there press `Esc` to go to command mode

3. *Save & Quit Mode*: used to save modified data and quit from vim editor
    - `:w`→ data will be saved in file
    - `:q`→ used to quit from vim editor
    - `:wq`→ save & quit
    - `:w!`→ forcefully saves data
    - `:q!`→ forcefully quit from vim editor
    - `:wq!`→ save and quit forcefully

## Search Commands

### GREP - Global Regular Expression Print
            This command is used to search for a word in a file
            Syntax: grep "word" filename
    
*Grep Filters*:

- `grep -i "word" filename`→ used to search word case-sensitively
- `grep -n "word" filename`→ used to print the words along with line numbers
- `grep -c "word" filename`→ used to print number of occurrences
- `grep -ni "word" filename`→ used to search word case-sensitively and also prints the line numbers
- `grep -ci "word" filename`→ gives the number of occurrences case-sensitively
- `grep -n -e "word1" -e "word2" -e "word3" filename`→to search multiple words in a single file
- `grep "word" filename1 filename2`→ to search single word in multiple files
- `grep -n "word" file1 file2`→ to search single word in multiple files also includes line numbers
- `cmp file1 file2` or `more file1 file2`→ To compare two files (only tells how many bytes difference)
- `diff file1 file2`→ To know data difference

## User & Permission Commands

### User Commands

- `cat /etc/passwd`→ To know all the users in our system
- `useradd username`→ To create a user
- `su - username`→ To log into a user
- `passwd username`→ To set password for a user
  ➡️ If we login through root, it doesn't ask password
- `id username`→ To get full information of userid (UID,GID & groups of the user)
  ➡️ Whenever we create a user, a folder named with user is created in home directory
- `userdel username`→ To delete a user
    but the folder created in home directory is not deleted by this command
- `rm -rf username`→ to delete the username
- `userdel -r username`→ To delete both user and folder at a time
- `useradd -e YYYY-MM-DD username`→ To set expiry date for a user
- `chage -l username`→ To know expiry date of a user and also password details
    ↪full information about user
- `cat /etc/group`→ To know all groups in our system
- `groupadd groupname`→ To add a group
    ↪for every user, a group is automatically created
- `groupdel groupname`→ To delete a group
    ↪This only deletes group but the user still exists but when we delete user (`userdel -r username`) then both user and group gets deleted
- `groupdel -f username`→ forecfully deletes the group but not user(use carefully as it has power to also delete primary group)
  
### Permission Commands

syntax: `-rw-r--r--`  
        ↪here -rw- → First three permissions are for user permissions   
               r-- → second three permissions for groups    
               r-- → last three permissions for others  

        ➡️ here r-read :4
                w-write :2
                x-execute :1
                hyphen(-) :0(nothing)
        for example if a file has permission
        `-rw-r--r--` then its permission number is 644
        likewise `rwxr-x--x` → 751
#### Changing permissions to a file
- `chmod` → command used to change permission of a file/folder
    chmod → changemode
- To give full permissions i.e., for users,groups&others
    `chmod 777 filename`
- To give permissions for 2 files at a time
    `chmod 671 file1 file2`
- If a file already has some permissions & we want to give only executable permissions
    `chmod +x filename`
- To remove or set default permissions to a file
    `chmod 644 filename`
        ➡️ 644 - default permissions
- For folders also same commands
    `chmod 777 folder1`
    ↪But if the folder has files in it the file permissions won't change.
- So to change the file permissions in a folder at a time
    `chmod -R 777 folder1`
- To change permissions for only to files in  folder
    `chmod -R 777 folder/file1 folder/file2`
- To change owners & groups for a file
    `chown user filename`   chown→change owner
    `chgrp group filename`  chgrp→change group
- To change both user & group at a time for a file
    `chown user:group filename`

### Find & Locate Commands
These commands are used to search for a file in linux system
First we need to update the database to use these commands → `updatedb`
- To locate a file→`locate filename` (it gives the path)
- for case sensitive `locate -i filename`
- Command to search all text files `locate *.txt`
- 