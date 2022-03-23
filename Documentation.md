# Documentation

## Setting up the First Node
1. On the first CentOS node, install Samba:
```
sudo yum install samba samba-client

```
2. Once Samba installs, start and enable all services:
```
systemctl start smb.service
systemctl enable smb.service
systemctl start nmb.service
systemctl enable nmb.service
firewall-cmd –permanent –zone=public –add-service=samba
firewall-cmd --zone=public --add-service=samba

```

## Making Users and Directory
1. Create a /samba directory to keep everything in:
```
mkdir /samba

```
2. Make a sambashare group and set ownership to sambashare:
```
groupadd sambashare
chgrp sambashare /samba

```
3. Make a new adm user via Samba:
```
useradd -M -d /samba/root -s /usr/sbin.nologin -G sambashare samba-adm

```
4. Make an adm directory and give the adm account perms:
```
mkdir samba-adm
chown samba-adm:sambashare /samba/samba-adm
chmod 2770 /samba/samba-adm

```
5. Give the adm account a password, then enable the account:
```
smbpasswd -a samba-adm
smbpasswd -e samba-adm

```
6. Create a user and group called sadmin. This group will have administrative privileges:
```
useradd -M -d /samba/users -s /usr/sbin/nologin -G sambashare admin
smbpasswd -a sadmin
*passwd*
smbpasswd -e sadmin
mkdir /samba/users
chown sadmin:sambashare /samba/users
sudo chmod 2770 /samba/users

```
7. Edit the smb.conf file:
```
nano /etc/samba/smb.conf

```
8. Append the following text to the conf file:

![text](https://user-images.githubusercontent.com/71239751/159758863-3c1ba163-0e01-467c-938b-f795e115a016.png)

9. Restart the Samba services:
```
systemctl restart smb.service
systemctl restart nmb.service

```
10. Repeat all of the previous steps on the second CentOS node

## Setting up the Windows Box
1. In File Explorer, right-click on _This PC_
2. Click _Add a network location_ then _Choose a custom network location_
3. In the _Internet or network address_ box, put the address of the Samba share:

![project](https://user-images.githubusercontent.com/71239751/159759623-765a7979-931c-45b7-95c6-1753ae2de19f.png)

4. Hit _Next_ and enter the login credentials
5. Enter a name for the network drive
6. Click _Finish_ and put a few files in the share to test it
7. Repeat the previous steps with the other server to connect it to Windows