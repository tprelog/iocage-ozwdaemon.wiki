## Running ozwdaemon as a service

**Download the latest rc service script**
- [`/usr/local/etc/rc.d/ozwdaemon`][ozw_init]
- Make it executable
```
curl -o /usr/local/etc/rc.d/ozwdaemon https://raw.githubusercontent.com/tprelog/iocage-ozwdaemon/master/overlay/usr/local/etc/rc.d/ozwdaemon
chmod +x /usr/local/etc/rc.d/ozwdaemon
```

---

### Configure ozwdaemon using sysrc
- See [HERE][init_L24] for more `sysrc` settings

```
# Set the mqtt server
sysrc ozw_mqtt_server=192.168.10.25
```

### Configure ozwdaemon using ozw_profile

**Download the latest ozw_profile**
- [`/root/.ozw_profile`][ozw_profile]
```
curl -o /root/.ozw_profile https://raw.githubusercontent.com/tprelog/iocage-ozwdaemon/master/overlay/root/.ozw_profile
```

**Configure**
- Variables set using `ozw_profile` will override `sysrc` settings
- Lines beginning with a `#` will be ignored
```
ee /root/.ozw_profile
```

To save and exit, press <kbd>ESC</kbd> then press <kbd>ENTER</kbd> twice

---

### Enable service and start
```
sysrc -f /etc/rc.conf ozwdaemon_enable=yes
service ozwdaemon start
```

---

## Other service commands

- view the service logs
```
service ozwdaemon logs
```

- check if the service is running
```
service ozwdaemon status
```

- restart the service
```
service ozwdaemon restart
```

[ozw_init]: https://github.com/tprelog/iocage-ozwdaemon/blob/master/overlay/usr/local/etc/rc.d/ozwdaemon
[init_L24]: https://github.com/tprelog/iocage-ozwdaemon/blob/master/overlay/usr/local/etc/rc.d/ozwdaemon#L20
[ozw_profile]: https://github.com/tprelog/iocage-ozwdaemon/blob/master/overlay/root/.ozw_profile
