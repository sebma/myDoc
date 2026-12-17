# Change the MTU of a Network Interface
```shell
iface=ens18 # to be adapted
$sudo ip link set dev $iface mtu 9000 # Not permanent
$sudo nmcli connection modify $iface 802-3-ethernet.mtu 9000
$sudo nmcli device reapply $iface
```
# Check the MTU
```shell
cat /sys/class/net/$iface/mtu
nmcli -g 802-3-ethernet.mtu connection show $iface
nmcli -g GENERAL.MTU device show $iface
ip link show dev $iface | grep -oP 'mtu\s\K\d+'
```
# If it does not work
```shell
journalctl -u NetworkManager -b --no-hostname | grep -i mtu
$sudo nmcli connection modify $iface 802-3-ethernet.mtu auto
nmcli -g 802-3-ethernet.mtu connection show $iface
```
