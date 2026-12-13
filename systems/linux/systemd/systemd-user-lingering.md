# Systemd user lingering
```shell
if loginctl show-user $lingeringUser --property=Linger | grep Linger=yes;then
	loginctl enable-linger $lingeringUser
fi
ls /var/lib/systemd/linger
loginctl show-user $lingeringUser --property=Linger
```
