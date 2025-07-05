# Ubuntu Essentials

### Operators

>`|`  Line Break\
>`;`  Run at same time\
>`&`  Command after initial\
>`&&` Command after successful initial

### Make executable .sh file

First line of code `#!/bin/bash` (Shabang)

Make Executable\
`chmod +x <dir/file>`

### KDE Neon

Open in Konsole\
`konsole <dir/file>`

Kill all related Processes\
`sudo fuser -km <dir/file>`

### Using Nano (Terminal Text Editor)

Install\
`sudo apt install nano`

Open File\
`sudo nano <dir/file>`

>`Ctrl+O` Save\
>`Ctrl+X` Exit

### User Administration

New User\
`adduser <user>`

Change Password\
`passwd <user>`

Give Sudo Permissions\
`usermod -aG sudo <user>`

Change Hostname\
`hostnamectl set-hostname new-hostname`

### File Management

Make Folder `sudo mkdir <dir>`

Make Nested Folders\
`sudo mkdir -p <dir>`

Remove Folder\
`sudo rmdir <dir>`

Change Directory\
`cd <dir>`

List Files\
`ls -l`

Check Permissions\
`id -u`

Change Ownership\
`chown <user:group> <file/folder>`

Change Ownership of All\
`chown -R <user:group> <file/folder>`

Copy/Paste\
`cp <-R> <-i> <-b> <from/dir> <to/dir>`

Cut/Rename\
`mv <from/dir> <to/dir>`

Zip/Unzip\
`unzip test.zip –d /home/user/destination`

### Package Manager

Update Repositories\
`apt-get install update`

Update Packages\
`apt-get install upgrade`

Search\
`apt search <package>`

Add Repository\
`sudo apt-add-repository <repo>`

Fix dpkg\
`sudodpkg --configure -a -fix dpkg`

### Disk Formatting

>`sudo mkfs -t ext4 /dev/sdXXX`\
>`mkfs <options> <-t type fs-options> device <size>`\
>`df -H`

exFat Compatibility\
`sudo apt-get install exfat-fuse exfat-utils`

List Disks
>`sudo parted -l`\
>`sudo lsblk -e`

Mount\
`sudo mount /dev/sdXXX <dir/file>`

Unmount\
`sudo umount /dev/sdXXX` or `sudo umount <dir/file>`

### Fix NTFS Permissions

>`local=_US.UTF-8`

### Clear out Ubuntu Software   

>`sudo apt-get update`\
>`sudo apt-get upgrade`\
>`sudo apt-get autoremove`

# Linux Apps

### Upgrade Proxmox VE 7.4 to 8.0

>`bash -c "$(wget -qLO - https://github.com/tteck/Proxmox/raw/main/misc/pve8-upgrade.sh)"`

### Using Screen

Install\
`sudo apt-get install screen`

Run Named Session\
`screen -S`

Reattach Screen\
`screen -r <pid,socket>`

Reattach Screen to Detached Session\
`screen -R`

List Sockets\
`screen -ls`

Run Detached (Daemon)\
`screen -Dms`

Close Detached Session\
`screen -X -S <pid,socket> quit`
