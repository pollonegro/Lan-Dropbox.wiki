The OpenVPN server running on your router can provide a secure connection back to your home network while you're away. If you need to access the router itself or any of your home network devices from afar, the OpenVPN server is a great and secure solution. This article provides a concise and correct procedure for setting up an OpenVPN server on your router.



1 - Install OpenVPN and other required packages to your router.

2 - Generate certificates necessary for both OpenVPN Server running on your router and the OpenVPN Client running on the (remote) client device you will be connecting from.

3 - Edit configuration files on your router to enable OpenVPN Server.

4 - Generate an .ovpn file for client devices.

5 - Copy an .ovpn file from your router to your clients.






Previous backup:

![backups](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/backup%20etc%20config.png)


### Install OpenVPN and Other Packages

SSH into your router and run:

``````console
opkg update && opkg install openvpn-openssl openssl-util luci-app-openvpn
``````

![Install](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/install%20openvpn.png)

![Install](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/lucivpn.png)


### Edit Configuration Files

create-certs.sh

[create-certs.sh](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/create-certs.sh)

``````console
#!/bin/sh
 
printf "\n\n  # Creating Directory Structure #\n\n"
printf %b "------------------------------------------------------------\n"
 
  PKI_DIR="/etc/openvpn/ssl"
 
    [ -d ${PKI_DIR} ] && rm -rf ${PKI_DIR}
      mkdir -p ${PKI_DIR} && chmod -R 0600 ${PKI_DIR}
      cd ${PKI_DIR}
 
    touch index.txt && touch index && echo 1000 > serial
    cp /etc/ssl/openssl.cnf ${PKI_DIR}
 
printf "\n\n  # Customizing openssl.cnf #\n\n"
printf %b "------------------------------------------------------------\n\n"
 
  PKI_CNF=${PKI_DIR}/openssl.cnf
 
    sed -i '/^dir/   s:=.*:= /etc/openvpn/ssl:'                ${PKI_CNF}
    sed -i '/^new_certs_dir/   s:=.*:= /etc/openvpn/ssl:'      ${PKI_CNF}
    sed -i '/.*Name/ s:= match:= optional:'                    ${PKI_CNF}
    sed -i '/organizationName_default/    s:= .*:= WWW Ltd.:'  ${PKI_CNF}
    sed -i '/stateOrProvinceName_default/ s:= .*:= London:'    ${PKI_CNF}
    sed -i '/countryName_default/         s:= .*:= GB:'        ${PKI_CNF}
    sed -i '/default_days/   s:=.*:= 3650:'                    ${PKI_CNF}
    sed -i '/default_bits/   s:=.*:= 4096:'                    ${PKI_CNF}
 
    cat >> ${PKI_CNF} <<"EOF"
[ my-server ] 
  keyUsage = digitalSignature, keyEncipherment
  extendedKeyUsage = serverAuth
 
[ my-client ] 
  keyUsage = digitalSignature
  extendedKeyUsage = clientAuth
EOF
 
printf "\n\n  # Generating Server PSK and CA, Server, & Client Certs #\n\n"
printf %b "------------------------------------------------------------\n"
 
  printf "\n\n  ...Generating Certifcate Authority Cert & Key...\n"
  printf %b "------------------------------------------------------------\n\n"
    openssl req -batch -nodes -new -keyout "ca.key" -out "ca.crt" -x509 -config ${PKI_CNF} -days 3650
 
  printf "\n\n  ...Generating Server Cert & Key...\n"
  printf %b "------------------------------------------------------------\n\n"
    openssl req -batch -nodes -new -keyout "my-server.key" -out "my-server.csr" -subj "/CN=my-server" -config ${PKI_CNF}
 
  printf "\n\n  ...Signing Server Cert...\n\n"
    openssl ca  -batch -keyfile "ca.key" -cert "ca.crt" -in "my-server.csr" -out "my-server.crt" -config ${PKI_CNF} -extensions my-server
 
  printf "\n\n  ...Generating Client Cert & Key...\n"
  printf %b "------------------------------------------------------------\n\n"
    openssl req -batch -nodes -new -keyout "my-client.key" -out "my-client.csr" -subj "/CN=my-client" -config ${PKI_CNF}
 
  printf "\n\n  ...Signing Client Cert...\n"
  printf %b "------------------------------------------------------------\n\n"
    openssl ca  -batch -keyfile "ca.key" -cert "ca.crt" -in "my-client.csr" -out "my-client.crt" -config ${PKI_CNF} -extensions my-client     
 
  printf "\n\n  ...Generating OpenVPN TLS PSK...\n"
  printf %b "------------------------------------------------------------\n\n"
    openvpn --genkey --secret tls-auth.key
 
  printf "\n  ...Generating Diffie-Hellman Cert...\n"
  printf %b "------------------------------------------------------------\n\n"
    printf "    # May take a while to complete (~25m on WRT3200ACM) #\n\n\n"
    openssl dhparam -out dh2048.pem 2048
 
printf "\n\n  ...Correcting Permissions...\n"
printf %b "------------------------------------------------------------\n"
  chmod 0600 ca.key dh2048.pem my-server.key my-client.key tls-auth.key
 
printf "\n\n  # Copying Certs & Keys to /etc/openvpn/ #\n"
printf %b "------------------------------------------------------------\n"
  cp ca.crt my-server.* my-client.* dh2048.pem tls-auth.key /etc/openvpn
 
printf "\n\n  . . .  DONE  . . .  \n\n\n"
``````



create-configs.sh

[create-configs.sh](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/create-configs.sh)

``````console
#!/bin/sh
 
# Modify /etc/config/network
  uci set network.vpnserver='interface'
  uci set network.vpnserver.proto='none'
  uci set network.vpnserver.ifname='ovpns0'
  uci set network.vpnserver.auto='1'
uci commit network
 
# Modify /etc/config/firewall
  uci add firewall rule
  uci set firewall.@rule[-1].name='Allow-OpenVPN-Inbound'
  uci set firewall.@rule[-1].target='ACCEPT'
  uci set firewall.@rule[-1].src='*'
  uci set firewall.@rule[-1].proto='tcpudp'
  uci set firewall.@rule[-1].dest_port='1194'
 
  uci add firewall zone
  uci set firewall.@zone[-1].name='vpnserver'
  uci set firewall.@zone[-1].input='ACCEPT'
  uci set firewall.@zone[-1].forward='REJECT'
  uci set firewall.@zone[-1].output='ACCEPT'
  uci set firewall.@zone[-1].masq='1'
  uci set firewall.@zone[-1].network='vpnserver'
 
  uci add firewall forwarding
  uci set firewall.@forwarding[-1].src='vpnserver'
  uci set firewall.@forwarding[-1].dest='wan'
 
  uci add firewall forwarding
  uci set firewall.@forwarding[-1].src='vpnserver'
  uci set firewall.@forwarding[-1].dest='lan'
uci commit firewall
 
# Modify /etc/config/openvpn
  uci set openvpn.vpnserver='openvpn'
  uci set openvpn.vpnserver.enabled='1'
  uci set openvpn.vpnserver.dev_type='tun'
  uci set openvpn.vpnserver.dev='ovpns0'
  uci set openvpn.vpnserver.port='1194'
  uci set openvpn.vpnserver.proto='udp'
  uci set openvpn.vpnserver.comp_lzo='yes'
  uci set openvpn.vpnserver.keepalive='10 120'
  uci set openvpn.vpnserver.persist_key='1'
  uci set openvpn.vpnserver.persist_tun='1'
  uci set openvpn.vpnserver.ca='/etc/openvpn/ca.crt'
  uci set openvpn.vpnserver.cert='/etc/openvpn/my-server.crt'
  uci set openvpn.vpnserver.key='/etc/openvpn/my-server.key'
  uci set openvpn.vpnserver.dh='/etc/openvpn/dh2048.pem'
  uci set openvpn.vpnserver.tls_auth='/etc/openvpn/tls-auth.key 0'
  uci set openvpn.vpnserver.mode='server'
  uci set openvpn.vpnserver.tls_server='1'
  uci set openvpn.vpnserver.server='192.168.200.0 255.255.255.0'
  uci set openvpn.vpnserver.topology='subnet'
  uci set openvpn.vpnserver.route_gateway='dhcp'
  uci set openvpn.vpnserver.client_to_client='1'
 
  uci add_list openvpn.vpnserver.push='comp-lzo yes'
  uci add_list openvpn.vpnserver.push='persist-key'
  uci add_list openvpn.vpnserver.push='persist-tun'
  uci add_list openvpn.vpnserver.push='topology subnet'
  uci add_list openvpn.vpnserver.push='route-gateway dhcp'
  uci add_list openvpn.vpnserver.push='redirect-gateway def1'
  uci add_list openvpn.vpnserver.push='route 192.168.200.0 255.255.255.0'
  uci add_list openvpn.vpnserver.push='dhcp-option DNS 192.168.1.1'
uci commit openvpn
``````


### Generate Certificates

``````console
cd /tmp && wget https://openwrt.org/_export/code/docs/guide-user/services/vpn/openvpn/server.setup?codeblock=3
 
mv server.setup?codeblock=3 create-certs.sh && chmod 754 ./create-certs.sh && ./create-certs.sh
``````

![Install](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/vpncertgenerating.png)

![Install](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/vpncertgenerating2.png)

![Install](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/vpncertgenerating3.png)




### Server - Enable & Start

``````console
/etc/init.d/openvpn enable && /etc/init.d/openvpn start
``````

Verify if the OpenVPN Server has successfully started by running:
``````console
 ps | grep "[o]penvpn(vpnserver)"
``````



### Clients - Generate .ovpn


Your OpenVPN Client will need an .ovpn-file to connect to your OpenVPN server. This section generates a my-server.ovpn file on your router so you can later copy it to your client devices.

To connect to your router remotely (from the internet) you will need to know the router's IP address or DNS name.

If you have a static IP from your ISP, copy/paste the script below as-is into your router.
If your ISP assigns a dynamic IP, you will need to use a DDNS Client service, then uncomment the wanIP=“dynamic.dns.name” line, replacing  dynamic.dns.name with your router's Dynamic DNS name.

![dinamic dns](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/dinamic%20dns.png)


Copy-paste the following commands into your router via the SSH session:


create-ovpn.sh

[create-ovpn.sh](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/create-ovpn.sh)

``````
#!/bin/sh
 
source /lib/functions/network.sh
network_find_wan wanIf
network_get_ipaddrs wanIP $wanIf
# wanIP="dynamic.dns.name"
 
OVPN_FILE="/etc/openvpn/my-server.ovpn"
 
cat >> ${OVPN_FILE} <<EOF
  client
  dev tun
  proto udp
  fast-io
  remote $wanIP 1194
  remote-cert-tls server
  nobind
  persist-key
  persist-tun
  comp-lzo no
  verb 3
  key-direction 1
EOF
 
echo '<ca>'    >> ${OVPN_FILE}
cat            >> ${OVPN_FILE} < /etc/openvpn/ca.crt        
echo '</ca>'   >> ${OVPN_FILE}
 
echo '<cert>'  >> ${OVPN_FILE}
cat            >> ${OVPN_FILE} < /etc/openvpn/my-client.crt 
echo '</cert>' >> ${OVPN_FILE}
 
echo '<key>'   >> ${OVPN_FILE}
cat            >> ${OVPN_FILE} < /etc/openvpn/my-client.key 
echo '</key>'  >> ${OVPN_FILE}
 
echo '<tls-auth>'   >> ${OVPN_FILE}
cat            >> ${OVPN_FILE} < /etc/openvpn/tls-auth.key 
echo '</tls-auth>'  >> ${OVPN_FILE}
 
# Display the generated OVPN_FILE
  printf "----- Generated .ovpn file ------\n\n"
  cat ${OVPN_FILE}
 
printf "\n\n\n  . . .  DONE  . . .  \n\n\n"
``````

![vpncreate](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/vpncreate1.png)

![vpncreate](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/vpncreate2.png)

![vpncreate](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/vpncreate3.png)

![vpncreate](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/vpncreate4.png)

![vpncreate](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/vpncreate5.png)



copy-certs.sh

![copy-certs.sh](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/copy-certs.png)

``````console
#!/bin/sh
 
echo /etc/openvpn/ca.crt       > /lib/upgrade/keep.d/openvpnserver
echo /etc/openvpn/my-server.* >> /lib/upgrade/keep.d/openvpnserver
echo /etc/openvpn/my-client.* >> /lib/upgrade/keep.d/openvpnserver
echo /etc/openvpn/dh2048.pem  >> /lib/upgrade/keep.d/openvpnserver
echo /etc/openvpn/tls-auth.*  >> /lib/upgrade/keep.d/openvpnserver
``````


Download certs and upload by scp:

![scp ovpn scripts](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/scp%20ovpn%20scripts.png)

Permissions:

![chmod](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/chmodscripts.png)


VPN Service Working:

![status vpn](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/statusvpn.png)

![vpnserver-luci](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/vpnserver-luci.png)

![enable start](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/1.png)

![process](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/2.png)

Download certificate por future client installation:

![cert](https://github.com/pollonegro/Lan-Dropbox/blob/master/img/ovpn/scp%20ovpn.png)





[INST. SOURCE](https://openwrt.org/docs/guide-user/services/vpn/openvpn/server.setup)




