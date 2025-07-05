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

### SSH and Hostname 

Change Hostname\
`hostnamectl set-hostname new-hostname`

Generate SSH Keys\
`ssh-keygen`​

> [!NOTE]
> Public Key: .pub\
> SSH Keyfile: .ppk\
> Private Key: .id_rsa\
> authorized_hosts: external servers (add public key)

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

# Minor CLI Fixes

### Clear out Ubuntu Software   

>`sudo apt-get update`\
>`sudo apt-get upgrade`\
>`sudo apt-get autoremove`

### Fix NTFS Permissions

> local=_US.UTF-8

### Enable Keyboard Backlight

Keyboard On\
`xset led on`

Keyboard Off\
`xset led off`

# Linux Apps

### Proxmox VE

Upgrade Proxmox VE 7.4 to 8.0\
>`bash -c "$(wget -qLO - https://github.com/tteck/Proxmox/raw/main/misc/pve8-upgrade.sh)"`

### Screen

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

### Samba

Make Share Directory\
`mkdir /home/<USER>/ServerShareDirectory/`
 
Modify Samba config\
`sudo nano /etc/samba/smb.conf`

>[ServerShareName]
> 
> comment = Shared Directory\
> path = /mnt/ServerShareDirectory\
> browseable = yes\
> read only = no\
> guest ok = no\
> valid users = <USER>\
> create mask = 0775\
> directory mask = 0775

Setup Samba Users

> `sudo useradd shares -G smbgrp`\
> `sudo smbpasswd -a username`\
> `sudo chown <user>:<group> <dev>`\
> `sudo chown <user>:<group> <path>`\
> `sudo ufw allow samba`\
> `sudo service smbd restart`

CIFS

> `sudo apt install cifs-utils`\
> `mkdir /<mount directory>`\
> `sudo mount -t cifs -o username=<USER> //<serverip/ServerShareName>/<ServerShareDirectory>`

> [!NOTE]
> Make Directory as user NOT root

Modify /etc/fstab\
`sudo nano /etc/fstab`

> //<serverip/share> <path> cifs <users> 0 0

# Minecraft (Spigot)

### Different Minecraft Java Versions
Tekkit 1.6.4 (Java 7)\
`sudo apt install openjdk-7-jre-headless`\
MC 1.0-1.11.1 (java 7)\
`sudo apt install openjdk-7-jre-headless`\
MC 1.12-1.16.5 (Java 8)\
`sudo apt install openjdk-8-jre-headless`\
MC 1.17-1.17.1 (Java 16)\
`sudo apt install openjdk-16-jre-headless`\
MC 1.18+ (Java 17)\
`sudo apt-get install openjdk-17-jre-headless`

Make Minecraft Server Directory

> `mkdir ~/Minecraft/ServerName/version`\
> `cd ~/Minecraft/ServerName/version`\
> `sudo wget "https://hub.spigotmc.org/jenkins/job/BuildTools/lastSuccessfulBuild/artifact/target/BuildTools.jar"`

Run Script\
`java -jar BuildTools.jar --rev latest`

Create run.sh

> #!/bin/bash\
> \
> screen java -Xmx6G -Xms1G -jar spigot.jar nogui

### Modify PDFs (PDFtk)

Install\
`sudo apt-get install pdftk`

Output File Details \
`pdftk <pdf> data_dump output <txt>`

Update File Info\
pdftk <pdf> update_info <txt> output <pdfcopy>