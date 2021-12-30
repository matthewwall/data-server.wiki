How to configure OPNsense router for data collection and monitoring.

## netdata

Install netdata using the GUI.

SSH in to the router for the following.
```
# modify the template copy
cd /usr/local/opnsense/service/templates/OPNsense/Netdata
cp -p netdata.conf netdata.conf-orig
vi netdata.conf

# add these sections
[registry]
  enabled = no   
[backend]
  enabled = yes
  destination = 192.168.X.Y:2003
  hostname = gateway
```

Finally, restart netdata using the GUI.

## netmon

```
# install speedtest
pkg search speedtest
pkg install py38-speedtest-cli-2.1.3

# create database
/usr/local/bin/curl http://192.168.X.Y:8086/query --data-urlencode 'q=CREATE DATABASE "net"'

# install the script that captures and uploads
mkdir -p /opt/netmon/bin
NEW /opt/netmon/bin/netmon.pl
chmod 755 /opt/netmon/bin/netmon.pl

# add options
NEW /etc/defaults/netmon.conf

# test it
/opt/netmon/bin/netmon.pl --verbose

# put the conf file in actions.d
NEW /usr/local/opnsense/service/conf/actions.d/actions_netmon.conf

# reload crontabs
service configd restart

# in the GUI go to system:settings:cron add a cron entry:
10,40 * * * * <save-data>
```
