### An Captive portal is a 'Rogue Access Point' defined as: 'is a wireless access point that has been installed on a secure network without explicit authorization from a local network administrator, whether added by a well-meaning employee or by a malicious attacker.'

The intention is to deceive the user and capture their credentials.

### Prerequisites: Preparing router:

Install NoDogSplash through SSh

``````console
opkg upgrade
opkg install nodogsplash
uci set nodogsplash.@instance[0].enabled=1
uci commit
/etc/init.d/nodogsplash start
/etc/init.d/nodogsplash enable
``````


Trough web interface go to:  `Network > Wifi > Add`

![Wifi interface](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/wifi.png)
![Wifi config](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/wifi2.png)

Finally Save & Apply and reboot

Edit `/etc/nodogsplash/htdocs/splash.html` (Main page of captive portal)

Check all with:   `ndsctl status`

Must return something similar to the following:

``````console
==================
NoDogSplash Status
====
Version: 0.9_beta9.9.9
Uptime: 0d 0h 0m 12s
Gateway Name: OpenWrt Nodogsplash
Managed interface: br-lan
Managed IP range: 0.0.0.0/0
Server listening: 192.168.13.1:2050
Splashpage: /etc/nodogsplash/htdocs/splash.html
Traffic control: no
Total download: 4 kByte; avg: 3.12533 kbit/s
Total upload: 8 kByte; avg: 5.822 kbit/s
====
Client authentications since start: 0
Current clients: 0
====
Blocked MAC addresses: none
Allowed MAC addresses: N/A
Trusted MAC addresses: none
========
``````

### A - Install PHP
Since the NoDogSplash server is not compatible with PHP, this allows me to use PHP with the default OpenWRT uHTTPd server without installing another independent web server. Installing PHP is easy through SSH with the command

```console
opkg install php5 php5-cgi
```
If this does not work, make sure you have the line `src/gz barrier_breaker_oldpackages http://downloads.openwrt.org/barrier_breaker/14.07/ar71xx/generic/packages/oldpackages/` in your `/etc/opkg.config` file and update the list of packages.

In `/etc/config/uhttpd`, add the interpreter of the line `list interpreter '.php=/usr/bin/php-cgi'` to the `main` section.

### B - Set up the welcome page and capture the credentials
We want to create a specific presentation page for our target environment in an attempt to trick users into sending their credentials. We could also try to run malicious JavaScript or serve a malicious file such as an executable file, a browser extension or PDF.

To capture the credentials sent, I use the following codes for the login form (snippet):

Main portal redirection:

![Main portal](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/cap1.png)

Collecting data:

![Password caption php](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/cap-php.png)

Writing to archive:

![Gmail redirection](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/cap-gmail1.png)

In one hand...
This page is served from the NoDogSplash server (/etc/nodegsplash/htdocs/) using port 2050. After a user enters their credentials and sends them, `location` redirects the user to gmail.com. As an example, I want to store the credentials in the router and send me an email to notify me once the credentials have been captured.

On the other hand...
It has been implemented online to cover the possibility of future campaigns of physing:

[Capacitive Portal online](http://emt-madrid.000webhostapp.com/)


### C - To send an alert by email, install msmtp on the router by executing the command:
```console
opkg install msmtp 
```
### D - Once installed, edit the configuration file /etc/msmtprc to include mail host information:
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/smtp.png)

The `php.ini` file must be edited to include the `sendmail_path = "/usr/bin/msmtp -C /etc/msmtprc` line.

The following code in `capture.php` to send an alert by email with certain information about the client and redirect them to a fake error page:

```console
$ip = $_SERVER['REMOTE_ADDR'];
$browser = $_SERVER['HTTP_USER_AGENT'];
$referrer = $_SERVER['HTTP_REFERER'];
```

The final result is an email alert and the credentials that are stored in a local file on the router (or in my case, hosted on the ftp server):

![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/pass.png)

![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ftp.png)

