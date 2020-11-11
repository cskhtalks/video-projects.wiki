# quickly itentify all available interfaces
$ ip a

$ timedatectl status

# set temporary IP addressing for an interface
$ sudo ip addr add 10.102.66.200/24 dev enp0s25

# to set link up or down
$ ip link set dev enp0s25 up
$ ip link set dev enp0s25 down

# to add default gateway
$ sudo ip route add default via 10.102.66.1

# to verify default route
$ ip route show

# update name server
$ sudo vim /etc/resolv.conf

# we can possibly use Dynamic IP address assignment by simple edit file: /etc/netplan/99_config.yaml
$ vim /etc/netplan/99_config.yaml
# this is for DHCP
network:
  version: 2
  renderer: networkd
  ethernets:
    enp3s0:
      dhcp4: true

# for static (indentation matter!!! no tab allowed)
network:
        version: 2
        renderer: networkd
        ethernets:
                enp0s3:
                        addresses:
                                - 10.0.2.20/24
                        gateway4: 10.0.2.2
                        nameservers:
                                addresses: [10.41.41.1, 1.1.1.1, 8.8.8.8]
                enp0s8:
                        dhcp4: true

$ sudo netplan apply

# configure DNS nameserver address manually at
$ sudo nano /etc/resolv.conf

# then don't forget to restart networking service
$ sudo systemctl restart networking

# to be able to install packages via apt, in my case, proxy is needed, so here is how
$ sudo nano /etc/apt/apt.conf
Acquire::http::proxy "http://username:password@PROXY_SERVER_IP:PORT/";
Acquire::https::proxy "https://username:password@PROXY_SERVER_IP:PORT/";
Acquire::socks::proxy "socks://username:password@PROXY_SERVER_IP:PORT/";

# now try this to see if it works
$ sudo apt update