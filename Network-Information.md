# Sample **/etc/network/interfaces**

```
# The primary network interface
auto ens3
#iface ens3 inet dhcp
iface ens3 inet static
address 192.168.122.225
netmask 255.255.255.0
gateway 192.168.122.1
dns-nameservers 192.168.122.225 8.8.8.8.8
```