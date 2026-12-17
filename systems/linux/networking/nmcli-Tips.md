# Change the MTU of a Network Interface
```shell
iface=ens18 # to be adapted
cat /sys/class/net/$iface/mtu
nmcli -g 802-3-ethernet.mtu connection show $iface
nmcli -g GENERAL.MTU device show "$iface"
ip link show dev $iface | grep -oP 'mtu\s\K\d+'
$sudo nmcli connection modify $iface 802-3-ethernet.mtu 9000
$sudo nmcli device reapply $iface
nmcli -g 802-3-ethernet.mtu connection show $iface
nmcli -g GENERAL.MTU device show "$iface"
ip link show dev $iface | grep -oP 'mtu\s\K\d+'
cat /sys/class/net/$iface/mtu
```
