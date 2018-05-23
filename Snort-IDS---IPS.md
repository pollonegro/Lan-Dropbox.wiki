### Is a free and open source network intrusion prevention system (NIPS) and network intrusion detection system (NIDS)

https://www.snort.org/

[OpenWRT Snort Official Instructions](https://wiki.openwrt.org/doc/howto/snort)


### Install:

```console
opkg update #update repo
opkg install snort #install snort
vi /etc/config/snort #Choose interface and config file
vi /etc/snort/snort.conf #Setup snort config file
/etc/init.d/snort enable #Run snort @ startup
/etc/init.d/snort start #Start snort now
```

As of 03/03/2016 this will only install snort and run it without the installed config. In order to start with the config you must edit the /etc/init.d/snort file.


```console
procd_set_param command $PROG "-q" "--daq-dir" "/usr/lib/daq/" "-i" "$interface" "-s" "-N"
```

with

```console
procd_set_param command $PROG "-c" "$config_file" "-q" "--daq-dir" "/usr/lib/daq/" "-i" "$interface" "-s" "-N"
```

### Configuration:

```console
snort -c "snort.conf" -i "lo" --daq-dir /usr/lib/daq
```

### Start:
```console
/etc/init.d/snort start
```