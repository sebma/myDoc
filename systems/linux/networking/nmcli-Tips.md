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
$ journalctl -u NetworkManager -b --no-hostname | grep -i fail.*mtu
Dec 17 11:58:37 NetworkManager[919]: <warn>  [1797505117.7040] platform-linux: do-change-link[2]: failure 22 (Invalid argument - mtu greater than device maximum), setting MTU to requested size is not possible
Dec 17 11:58:37 NetworkManager[919]: <warn>  [1797505117.7041] device (ens18): mtu: failure to set MTU. Did you configure the MTU correctly?
$ $sudo nmcli connection modify $iface 802-3-ethernet.mtu auto
$ nmcli -g 802-3-ethernet.mtu connection show $iface
```
