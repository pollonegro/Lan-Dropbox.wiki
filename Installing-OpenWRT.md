## 2 - Tor proxy and anonymizing setup

### A - Login to the router via ssh, and take backup of all related configuration files, change the ssh IP according to your setup.
```console
ssh root@192.168.1.1
cp /etc/config/network  /etc/config/network.bac
cp /etc/config/dhcp     /etc/config/dhcp.bac
cp /etc/config/firewall /etc/config/firewall.bac
cp /etc/config/wireless /etc/config/wireless.bac
```
### B - Edit /etc/config/network and add a new network interface wifi
```console
config interface   'wifi'
    option proto   'static'
    option ipaddr  '192.168.2.1'
    option netmask '255.255.255.0'
```
### C - Edit /etc/config/dhcp and create new DHCP pool for the wifi interface
```console
config dhcp 'wifi'
    option interface    'wifi'
    option start        '100'    
    option limit        '150'    
    option leasetime    '12h' 
```
### D - Edit /etc/config/firewall and create a new firewall zone wifi and setup forwarding rules
```console
config zone
    option name    'wifi'
    option input   'ACCEPT'
    option output  'ACCEPT'
    option forward 'REJECT'
    option network 'wifi'

config forwarding
    option src     'wifi'
    option dest    'wan' 

config forwarding
    option src     'wan'
    option dest    'wifi'
```
### E - Edit /etc/config/wireless to modify the existing Wi-Fi hotspot setup, change the option network to wifi from lan in the wifi-iface section.
```console
config wifi-device    'radio0'
    option type       'mac80211'
    option hwmode     '11g'
    option path       'platform/ar933x_wmac'
    option htmode     'HT20'
    option channel    '1'
    option country    'IN'
    option txpower    '20'

config wifi-iface
    option device     'radio0'
    option ssid       'TorAP'
    option mode       'ap'
    option network    'wifi'
    option disabled   '0'
    option encryption 'psk2'
    option key        '2GardeniasParaTi'
```
### F - Bring up the wifi network interface and restart dnsmasq and network service.
```console
ifup wifi
/etc/init.d/dnsmasq  restart
/etc/init.d/network  restart
```
## OpenWrt tor setup

### G - Install Tor
```console
opkg update
opkg install tor
```
### H - I store the Tor related data in the /etc/tor/data folder instead of /var/lib/tor
```console
mkdir -p /etc/tor/data
```
### I - Backup 
```console
cp /etc/tor/torrc /etc/tor/torrc.bac
```
### J - Create a new Tor config file
```console
nano /etc/tor/torrc
```
### K - Configuration:
```console
DataDirectory /etc/tor/data/
Log notice file /etc/tor/data/notices.log

AllowUnverifiedNodes middle,rendezvous
VirtualAddrNetworkIPv4 10.192.0.0/11
AutomapHostsSuffixes .onion,.exit
AutomapHostsOnResolve 1

TransPort 9040
TransListenAddress 192.168.2.1

DNSPort 9053
DNSListenAddress 192.168.2.1

SocksPort 9050
SocksBindAddress 192.168.2.1:9050
SocksBindAddress 192.168.1.1:9050
```

### L - Tor start:
```console
/etc/init.d/tor start
```
### M - Monitor the Tor log data
```console
tail -f /etc/tor/data/notices.log (create first archive if dont exist)
```
edit Tor init script, `/etc/init.d/tor` to successfully start tor at every boot. I've to add some delay before starting the main tor process. Add sleep 30 before the procd_open_instance line close to the end of `/etc/init.d/tor` file.


## N - Firewall rules to forward all internet traffic through Tor network
Add iptables rules to forward all traffic from wlan0 interface through Tor network.

### O - Edit `/etc/firewall.user` file:
```console
tor_rules() {
iptables -t nat -A PREROUTING -i wlan0 -p tcp --dport 22 -j REDIRECT --to-ports 22
iptables -t nat -A PREROUTING -i wlan0 -p tcp --dport 9050 -j REDIRECT --to-ports 9050
iptables -t nat -A PREROUTING -i wlan0 -p udp --dport 53 -j REDIRECT --to-ports 9053
iptables -t nat -A PREROUTING -i wlan0 -p tcp --syn -j REDIRECT --to-ports 9040
}
tor_rules
```
### P - Restart the firewall service to take the changes effect.
```console
/etc/init.d/firewall restart
```
This rules wouldn't redirect ssh and SOCKS proxy requests from any device connected through WiFi .

### Q - Avoiding  issues due to low RAM
Adding a swap space will improve the scenario to a great extent, 8-16 MB of swap space is fine, it never consumes more than 2-3 MB of swap space.
To add swap space, it may used a dedicated swap partition or simply create a swap file and use it.
```console
dd if=/dev/zero of=/swap_file bs=1M count=32
mkswap /swap_file
echo 95 > /proc/sys/vm/swappiness
swapon /swap_file
```
### R - To make it permanent add vm.swappiness=95 to the `/etc/sysctl.conf` file.
```console
echo 'vm.swappiness=95' >>  /etc/sysctl.conf
```
Add swapon /swap_file to `/etc/rc.local` before the `exit 0` line, that's all. Here's how you can check memory usage after activating the swap.

## S - Test the OpenWrt Tor transparent proxy and auto forwarding
Connect a device to the new Wi-Fi hotspot, the connected device should receive a IP address in the 192.168.2.0/24 range. Check if Tor working or not, open up https://check.torproject.org/ in a browser to verify.

For check your public IP
```console
wget -cq http://ident.me -O -
```
In firefox proxy configuration is pretty simple, open Edit > Preferences > Advanced > Network > Connection > Settings from the menu bar. Then choose Manual proxy configuration set SOCKS host to 192.168.2.1 and Port 9050 and SOCKS v5 and must check the Remote DNS option. A screenshot bellow,
![](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ff_proxy_config.png)

