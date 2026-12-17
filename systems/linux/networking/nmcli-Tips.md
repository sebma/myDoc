# Change the MTU of a Network Interface
```shell
iface=ens18 # to be adapted
nmcli -g 802-3-ethernet.mtu connection show $iface
sudo nmcli connection modify $iface 802-3-ethernet.mtu 9000
nmcli -g 802-3-ethernet.mtu connection show $iface
```
