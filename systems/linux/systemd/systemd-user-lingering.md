# Systemd user lingering
```shell
if loginctl show-user $lingeringUser --property=Linger | grep Linger=yes -q;then
	loginctl enable-linger $lingeringUser
fi
ls /var/lib/systemd/linger/$lingeringUser
loginctl show-user $lingeringUser --property=Linger
```
