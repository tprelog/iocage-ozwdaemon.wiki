[rule_set]: https://github.com/tprelog/iocage-homeassistant/wiki/Using-a-USB-Z-Wave-or-Zigbee-controller
[ozw_rc]: https://github.com/tprelog/iocage-ozwdaemon/wiki/autostart-and-rc-service#running-ozwdaemon-as-a-service


**Manual Installation and Update Guide for ozwdaemon on FreeNAS 11.3**

## Create a new jail for ozwdaemon
- *This jail requires a [pre-existing custom devfs_ruleset][rule_set]*
- This example will `--name` the jail `ozwdaemon`
```
iocage create -r 11.3-RELEASE dhcp=on bpf=yes vnet=on boot=on allow_raw_sockets=1 devfs_ruleset=99 --name ozwdaemon
```
## Install requirements
- Connect to the jail console and install some dependencies
```
iocage console ozwdaemon
pkg install -y bash cmake curl gcc git-lite gmake libunwind pkgconf qt5-core qt5-buildtools qt5-qmake qt5-remoteobjects qt5-websockets rapidjson
```

- clone - build - install `qtmqtt`
```
git clone -b 5.13 https://github.com/qt/qtmqtt.git /usr/local/src/qtmqtt \
  && cd /usr/local/src/qtmqtt \
  && /usr/local/lib/qt5/bin/qmake QT_BUILD_PARTS="libs tools" CONFIG+=release \
  && make && make install && cd
```

- clone - build - install `open-zwave`
```
git clone https://github.com/OpenZWave/open-zwave.git /usr/local/src/open-zwave \
  && cd /usr/local/src/open-zwave \
  && make && make install && cd
```

## Installing ozwdaemon
I needed the following changes to build this on FreeNAS ( FreeBSD 11.3-RELEASE )
- edit: `qt-openzwave.pri` -- Change `-Wno-deprecated-copy` to `-Wno-deprecated`
- edit: `qt-ozwdaemon/Makefile` -- Remove `-lresolv`

The following command will make these changes using `sed`

**clone - build - install `ozwdaemon`**
```
setenv BUILDNUMBER 0

git clone https://github.com/OpenZWave/qt-openzwave.git /usr/local/src/qt-openzwave \
  && cd /usr/local/src/qt-openzwave \
  && sed -i .orig 's|-Wno-deprecated-copy|-Wno-deprecated|g' qt-openzwave.pri \
  && /usr/local/lib/qt5/bin/qmake -r CONFIG+=release "BUILDNUMBER=$BUILDNUMBER" \
  && sed -i .orig 's| -lresolv||g' qt-ozwdaemon/Makefile \
  && make && make install && cd
```

## Running ozwdaemon
- **[`ozwdaemon` as a service][ozw_rc]**
- `ozwdaemon` from the command line
```bash
ozwdaemon -s /dev/cuaU0 -c /usr/local/etc/openzwave -u /root --mqtt-server 192.168.10.15
ozwdaemon --help  # To show more options
```

## Getting Updates
 
- Update system packages
```
iocage console ozwdaemon
pkg update && pkg upgrade
```

- Update `qtmqtt`
```
cd /usr/local/src/qtmqtt \
  && /usr/local/lib/qt5/bin/qmake -r \
  && make distclean \
  && git pull \
  && /usr/local/lib/qt5/bin/qmake QT_BUILD_PARTS="libs tools" CONFIG+=release \
  && make && make install && cd
```

- Update `open-zwave`
```
cd /usr/local/src/open-zwave \
  && make clean \
  && git pull \
  && make && make install && cd
```

- Update `ozwdaemon`
```
setenv BUILDNUMBER 0

cd /usr/local/src/qt-openzwave \
  && /usr/local/lib/qt5/bin/qmake -r \
  && make distclean \
  && git pull \
  && sed -i .orig 's|-Wno-deprecated-copy|-Wno-deprecated|g' qt-openzwave.pri \
  && /usr/local/lib/qt5/bin/qmake -r CONFIG+=release "BUILDNUMBER=$BUILDNUMBER" \
  && sed -i .orig 's| -lresolv||g' qt-ozwdaemon/Makefile \
  && make && make install && cd
```