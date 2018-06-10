## Performance and security hacks

- Ubuntu (Debian maybye)
- Nginx - more security and performance
- PHP - more security and performance
- tmpfs to RAM
- Ubuntu PPA
- Upgrade rtorrent/libtorrent with **rtupdate**

### - **Ubuntu PPA**
- You can use latest stable version of nginx server by Ubuntu PPA
https://launchpad.net/~nginx/+archive/ubuntu/stable

- You can use latest stable version of PHP by Ubuntu PPA
https://launchpad.net/~ondrej/+archive/ubuntu/php


### - **Permanent tmpfs to RAM**
`sudo nano /etc/fstab`

add this line

_tmpfs /tmp tmpfs defaults,noatime,nosuid,nodev,noexec,mode=1777,size=1024M 0 0_

**size 1024M** can be changed, I recommend half of your total RAM.

This is for more security **nosuid,nodev,noexec**

### - **For more performance disk IOPS**
add this flags

_noatime_

to tmpfs and you can also to next partitions in **/etc/fstab** for more performance

### - **Upgrade rtorrent/libtorrent with "rtupdate"**
If you have rtorrent/libtorrent 0.9.6/0.13.6, you can upgrade it to 0.9.7/0.13.7 with

`sudo rtupdate`

I recommend that you then have to rebuild the script with the new rtorrent 0.9.7 option without compiling it but with compiling new rutorrent.