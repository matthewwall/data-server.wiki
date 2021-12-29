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
  destination = 192.168.95.60:2003
  hostname = gateway
```

Finally, restart netdata using the GUI.

