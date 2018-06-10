## Performance and security hacks

- Ubuntu (Debian maybye)
- Nginx - more security and performance
- PHP - more security and performance
- tmpfs to RAM
- Ubuntu PPA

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

to tmpfs and you can also to next partitions in **sudo nano /etc/fstab** for more performance