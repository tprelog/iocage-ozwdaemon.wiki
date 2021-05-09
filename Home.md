## Create an iocage jail running [ozwdaemon][ozw]

##### :warning: _This is an unofficial build is no longer actively maintained_

**Z-Wave JS has become the recommend Z-Wave integration for Home Assistant**
- https://www.home-assistant.io/integrations/zwave_js


**You should consider using Z-Wave JS to MQTT instead**
- Includes Z-Wave JS Server (Using MQTT is optional)
- Check TrueNAS Community Plugins on your NAS for easy installation
- https://github.com/tprelog/iocage-zwavejs2mqtt

---

#### :information_source: _Using ozwdaemon requires a custom devfs_ruleset_

>To directly access devices like the Aeotec Gen-5 Z-Stick, Nortek HUSBZB-1 or similar USB controllers inside an iocage jail, you will need to use a custom devfs_ruleset. Before a jail can use the custom ruleset, it must first be created on the FreeNAS host.

- [Using a USB Z-Wave Controller][add_ruleset]

[add_ruleset]: https://github.com/tprelog/iocage-homeassistant/wiki/Using-a-USB-Z-Wave-or-Zigbee-controller
[ozw]: https://github.com/OpenZWave/qt-openzwave#qt-openzwave

#### Installation
- [Manual Install Guide](https://github.com/tprelog/iocage-ozwdaemon/wiki/Manual-Guide#create-a-new-jail-for-ozwdaemon)

#### Configuration
- [Running ozwdaemon as a service](https://github.com/tprelog/iocage-ozwdaemon/wiki/autostart-and-rc-service#running-ozwdaemon-as-a-service)

####  Updating
- [Manual Update Guide](https://github.com/tprelog/iocage-ozwdaemon/wiki/Manual-Guide#getting-updates)


