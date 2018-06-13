## Performance and security hacks

- Ubuntu (Debian maybe)
- Nginx - more security and performance
- PHP - more security and performance
- tmpfs to RAM
- Ubuntu PPA
- Upgrade rtorrent/libtorrent with **rtupdate**
- GCC PPA

### - **Ubuntu PPA**
- You can use latest stable version of nginx server by Ubuntu PPA
https://launchpad.net/~ondrej/+archive/ubuntu/nginx

- You can use latest stable version of PHP by Ubuntu PPA
https://launchpad.net/~ondrej/+archive/ubuntu/php

- You can use latest stable version od GCC by Ubuntu PPA

https://launchpad.net/~ubuntu-toolchain-r/+archive/ubuntu/ppa

### - **Nginx server**

**multi_accept on;**
You can ucomment this line for more performance.

**ssl_ciphers**

`sudo nano /etc/nginx/nginx.conf`

Add this line

`ssl_ciphers EECDH+CHACHA20:EECDH+AES128:RSA+AES128:EECDH+AES256:RSA+AES256:EECDH+3DES:RSA+3DES:!MD5;`

after `ssl_prefer_server_ciphers on`

to something as

`ssl_ciphers EECDH+CHACHA20:EECDH+AES256:RSA+AES256;`

you can remove ciphers which are less secure as MD5 or AES128 or slow 3DES

**SSL Settings**

`ssl_protocols TLSv1.0 TLSv1.1 TLSv1.2; # Dropping SSLv3, ref: POODLE`

from this line, you can remove old **TLSv1.0 TLSv1.1**

** **

add this after this "_worker_connections 768_"

`# optmized to serve many clients with each thread, essential for linux -- for testing environment`

    use epoll;

Here as this:

        events {
        worker_connections 768;
        # optmized to serve many clients with each thread, essential for linux -- for testing environment
        use epoll;

**GZIP compressions**

uncomment these

         gzip_vary on;
         gzip_proxied any;
         gzip_comp_level 1;
         gzip_buffers 16 8k;
         gzip_http_version 1.1;
         gzip_types text/plain text/css application/json application/javascript text/xml application/xml application/xml+rss text/javascript;

You can modify this from 1 to 9, larger number is better compression, but more CPU usage

`gzip_comp_level`


### - **DHE (Ephemeral Diffie-Hellman) key**

By default, Nginx uses a 1028-bit DHE (Ephemeral Diffie-Hellman) key, which is relatively easy to decrypt. A key with a 2048-bit length is secure enough and recommended by the Mozilla Foundation. It is also possible 4096-bit.

You can change by this command

`sudo openssl dhparam -out /etc/nginx/ssl/dhparam.pem 2048`

This is going to take about 5 minutes to finish.

Once it is complete, open the default Nginx configuration file again:

`sudo nano /etc/nginx/sites-available/default`
On a new line inside **server** block, define the location of your custom DHE key:

`ssl_dhparam  /etc/nginx/ssl/dhparam.pem;`

It should look like this

`ssl_certificate_key /etc/nginx/ssl/example.com.key;`

`ssl_dhparam /etc/nginx/ssl/dhparam.pem;`

!!! After all **nginx** change reboot server, if **rutorrent** not work, reinstal rtinst. This change will be work. !!!

### - **Permanent tmpfs to RAM**
`sudo nano /etc/fstab`

add this line

_tmpfs /tmp tmpfs defaults,noatime,nosuid,nodev,noexec,mode=1777,size=1024M 0 0_

**size 1024M** can be changed, I recommend half of your total RAM.

This is for more security **nosuid,nodev,noexec**

**For more performance disk IOPS**

add this flags

_noatime_

to tmpfs and you can also to next partitions in **/etc/fstab** for more performance

### - **Upgrade rtorrent/libtorrent with "rtupdate"**

If you have rtorrent/libtorrent 0.9.6/0.13.6, you can upgrade it to 0.9.7/0.13.7 with

`sudo rtupdate`

I recommend that you then have to rebuild the script with the new rtorrent 0.9.7 option without compiling it but with compiling new rutorrent.