### Create an iocage jail on FreeNAS / FreeBSD running [ozwdaemon][ozw]

:warning:  *This unofficial installation method is not supported by the ozwdaemon project*

#### :warning: _This jail requires a custom devfs_ruleset_

>To directly access devices like the Aeotec Gen-5 Z-Stick, Nortek HUSBZB-1 or similar USB controllers inside an iocage jail, you will need to use a custom devfs_ruleset. Before a jail can use the custom ruleset, it must first be created on the FreeNAS host.

- [Using a USB Z-Wave Controller][add_ruleset]

[add_ruleset]: https://github.com/tprelog/iocage-homeassistant/wiki/Using-a-USB-Z-Wave-or-Zigbee-controller
[ozw]: https://github.com/OpenZWave/qt-openzwave#qt-openzwave

---

### Installation
- [Manual Install Guide](https://github.com/tprelog/iocage-ozwdaemon/wiki/Manual-Guide#create-a-new-jail-for-ozwdaemon)

### Configuration
- [Running ozwdaemon as a service](https://github.com/tprelog/iocage-ozwdaemon/wiki/autostart-and-rc-service#running-ozwdaemon-as-a-service)

###  Updating
- [Manual Update Guide](https://github.com/tprelog/iocage-ozwdaemon/wiki/Manual-Guide#getting-updates)


