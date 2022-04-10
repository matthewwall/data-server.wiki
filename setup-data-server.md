Instructions for setting up a server for monitoring and reporting.

## basic packages
```
# for debian systems
apt install sudo
sudo apt install aptitude parted
sudo apt install rsync screen postfix htop
sudo apt install lm-sensors net-tools curl wget
sudo apt install emacs-nox
sudo apt install git
```

## basic system setup
```
# get rid of useless spewage
sudo mv /etc/motd /etc/motd-orig

# send root mail to a collective location (replace root-mail@example.com with your address)
echo root-mail@example.com | sudo tee -a /root/.forward
```

## additional storage

Consider `xfs` instead of `ext4`.  Replace `sdX` with the appropriate device name.
```
# prepare the storage device
parted -s -a optimal /dev/sdX mklabel gpt
parted -s -a optimal /dev/sdX mkpart primary 0% 100%
mkfs -t ext4 /dev/sdX1

# mount the storage at /data
mkdir /data
echo "UUID=xxx /data ext4 errors=remount-ro 0 0" >> /etc/fstab
mount -a
```

## dynamic dns

This is an example using freedns v1 protocol.  Replace `XXX` with appropriate key, or use the invocation appropriate for the non-freedns invocation.
```
sudo mkdir /var/log/dyndns
```
/etc/cron.d/freedns
```
3,8,13,18,23,28,33,38,43,48,53,58 * * * * root /usr/bin/wget --no-check-certificate -q -O - https://freedns.afraid.org/dynamic/update.php?XXX >> /var/log/dyndns/freedns.log 2>&1
```
/etc/logrotate.d/dyndns
```
/var/log/dyndns/*.log {
  rotate 12
  monthly
  compress
  missingok
  notifempty
}
```

## rsyslog server

/etc/rsyslog.d/10-rsyslog-server.conf
```
# rsyslog psychemag remote log setup

# Receive logs using tcp or udp

$ModLoad imudp
$UDPServerRun 514

$ModLoad imtcp
$InputTCPServerRun 514

# Remote logs go into a separate directory for each client.  These are the
# files on a regular redhat host.  Use that same pattern when storing files
# to local storage.

$template DYNkernel,"/data/rsyslog/%HOSTNAME%/kernel"
$template DYNmessages,"/data/rsyslog/%HOSTNAME%/messages"
$template DYNsecure,"/data/rsyslog/%HOSTNAME%/secure"
$template DYNmaillog,"/data/rsyslog/%HOSTNAME%/maillog"
$template DYNcron,"/data/rsyslog/%HOSTNAME%/cron"
$template DYNspooler,"/data/rsyslog/%HOSTNAME%/spooler"
$template DYNboot,"/data/rsyslog/%HOSTNAME%/boot.log"
$template DYNsystemd,"/data/rsyslog/%HOSTNAME%/systemd"
$template DYNjournald,"/data/rsyslog/%HOSTNAME%/journald"
$template DYNapp,"/data/rsyslog/%HOSTNAME%/%PROGRAMNAME%.log"

# save all of the logs to local storage
if $syslogfacility-text == 'kern' then ?DYNkernel
else if $syslogfacility-text == 'authpriv' then ?DYNsecure
else if $syslogfacility-text == 'mail' then -?DYNmaillog
else if $syslogfacility-text == 'cron' then ?DYNcron
else if $syslogfacility-text == 'uucp' then ?DYNspooler
else if $syslogfacility-text == 'news' then ?DYNspooler
else if $syslogfacility-text == 'local7' then ?DYNboot
else if $programname == 'systemd' then ?DYNsystemd
else if $programname == 'systemd-logind' then ?DYNsystemd
else if $programname startswith 'journal' then ?DYNjournald
else if $programname == 'nginx' then ?DYNapp
else if $programname == 'httpd' then ?DYNapp
else if $programname == 'gitlab' then ?DYNapp
else if $programname == 'influxd' then ?DYNapp
else if $programname == 'grafana-server' then ?DYNapp
else if $programname == 'confluence' then ?DYNapp
else if $programname == 'jira' then ?DYNapp
else ?DYNmessages

# stop here for everything other than the syslog server
:hostname,!isequal,"RSYSLOG_SERVER_HOSTNAME" stop
```

/etc/logrotate.d/rsyslog-server
```
/data/rsyslog/*/kernel
/data/rsyslog/*/messages
/data/rsyslog/*/secure
/data/rsyslog/*/boot.log
/data/rsyslog/*/maillog
/data/rsyslog/*/cron
/data/rsyslog/*/spooler
/data/rsyslog/*/systemd
/data/rsyslog/*/journald
/data/rsyslog/*/*.log
{
  compress
  missingok
  weekly
  rotate 600
  dateext
  delaycompress
}
```

```
sudo mkdir /data/rsyslog
sudo systemctl stop rsyslog
sudo systemctl start rsyslog
```

## nginx

Use nginx as primary web server.  This will be a reverse proxy for other services on this machine that also provide a web interface.  Modify the index file as appropriate, for example with links to various subsystems.
```
# install nginx
sudo apt install nginx

# create a generic landing page
sudo rm /var/www/html/index.nginx-debian.html
INSTALL /var/www/html/index.html

# shutdown nginx while we reconfigure
sudo systemctl stop nginx
sudo /etc/init.d/nginx stop

# configure site
rm /etc/nginx/sites-enabled/default
INSTALL /etc/nginx/sites-available/data.example.com
ln -s ../sites-available/data.example.com /etc/nginx/sites-enabled/data.example.com

# create a place for configurations
mkdir /etc/nginx/sub.d

# start nginx
sudo systemctl start nginx
sudo /etc/init.d/nginx start
```

## influx
```
cd /tmp
wget https://dl.influxdata.com/influxdb/releases/influxdb-1.8.10-static_linux_amd64.tar.gz
sudo tar xvfz /tmp/influxdb-1.8.10-static_linux_amd64.tar.gz -C /opt
sudo ln -s influxdb-1.8.10-1 /opt/influxdb

sudo useradd --system influxdb
sudo mkdir /etc/influxdb
sudo mkdir /var/lib/influxdb
sudo mkdir /var/lib/influxdb/data
sudo mkdir /var/lib/influxdb/wal
sudo mkdir /var/lib/influxdb/meta
sudo chown -R influxdb.influxdb /var/lib/influxdb
sudo mkdir /var/log/influxdb
sudo chown -R influxdb.influxdb /var/log/influxdb

sudo cp /opt/influxdb/influxdb.conf /etc/influxdb/influxdb.conf-orig
sudo cp /etc/influxdb/influxdb.conf-orig /etc/influxdb/influxdb.conf

# keep data in separate storage area
sudo mv /var/lib/influxdb /data
sudo ln -s /data/influxdb /var/lib/influxdb

# do the local configuration
EDIT /etc/influxdb/influxdb.conf

# ensure logging to separate area
INSTALL /etc/rsyslog.d/influxdb.conf

# enable log rotation
INSTALL /etc/logrotate.d/influxdb

# start up - systemd
INSTALL /etc/systemd/system/influxdb.service
sudo systemctl daemon-reload
sudo systemctl enable influxdb
sudo systemctl start influxdb

# start up - init.d
INSTALL /etc/init.d/influxdb
chmod 755 /etc/init.d/influxdb
sudo update-rc.d influxdb defaults
sudo /etc/init.d/influxdb start

# make reverse proxy
INSTALL /etc/nginx/sub.d/influx.sub
sudo systemctl restart nginx
sudo /etc/init.d/nginx restart
```

Here is the basic configuration that will enable netdata via graphite.
```
diff /etc/influxdb/influxdb.conf /etc/influxdb/influxdb.conf-orig 
413c413
<   enabled = true
---
>   # enabled = false
416c416
<   bind-address = ":2003"
---
>   # bind-address = ":2003"
```

## grafana
```
cd /tmp
wget https://dl.grafana.com/enterprise/release/grafana-enterprise-8.3.3.linux-amd64.tar.gz
sudo tar xvfz /tmp/grafana-enterprise-8.3.3.linux-amd64.tar.gz -C /opt
sudo ln -s grafana-8.3.3 /opt/grafana

sudo useradd --system grafana
sudo mkdir /etc/grafana
sudo mkdir /var/lib/grafana
sudo mkdir /var/lib/grafana/plugins
sudo mkdir /var/lib/grafana/provisioning
sudo mkdir /var/lib/grafana/dashboards
sudo chown -R grafana.grafana /var/lib/grafana
sudo mkdir /var/log/grafana
sudo chown -R grafana.grafana /var/log/grafana

sudo cp /opt/grafana/conf/sample.ini /etc/grafana/grafana.ini-orig
sudo cp /etc/grafana/grafana.ini-orig /etc/grafana/grafana.ini

# keep data in separate storage area
sudo mv /var/lib/grafana /data
sudo ln -s /data/grafana /var/lib/grafana

# do the local configuration
EDIT /etc/grafana/grafana.ini

# ensure logging to separate area
INSTALL /etc/rsyslog.d/grafana.conf

# enable log rotation
INSTALL /etc/logrotate.d/grafana

# start up - systemd
INSTALL /etc/systemd/system/grafana.service
sudo systemctl daemon-reload
sudo systemctl enable grafana
sudo systemctl start grafana

# start up - init.d
INSTALL /etc/init.d/grafana
chmod 755 /etc/init.d/grafana
sudo update-rc.d grafana defaults
sudo /etc/init.d/grafana start

# make reverse proxy
INSTALL /etc/nginx/sub.d/grafana.sub
sudo systemctl restart nginx
sudo /etc/init.d/nginx restart
```

Here is a basic configuration.
```
diff /etc/grafana/grafana.ini /etc/grafana/grafana.ini-orig 
14c15
< data = /var/lib/grafana
---
> ;data = /var/lib/grafana
20c21
< logs = /var/log/grafana
---
> ;logs = /var/log/grafana
23c24
< plugins = /var/lib/grafana/plugins
---
> ;plugins = /var/lib/grafana/plugins
26c27
< provisioning = conf/provisioning
---
> ;provisioning = conf/provisioning
49d49
< root_url = %(protocol)s://data.example.com/grafana/
1107c1107
< path = /var/log/grafana
---
> ;path = data/log
```

## netdata
```
mkdir /tmp/netdata
cd /tmp/netdata

# download pieces: kickstart script, static64 tarball, checksums
curl -s https://my-netdata.io/kickstart-static64.sh > kickstart-static64.sh
curl -s https://api.github.com/repos/netdata/netdata/releases/latest | grep "browser_download_url.*gz.run" | cut -d '"' -f 4 | wget -qi -
curl -s https://api.github.com/repos/netdata/netdata/releases/latest | grep "browser_download_url.*txt" | cut -d '"' -f 4 | wget -qi -

# install
sudo bash /tmp/netdata/kickstart-static64.sh --non-interactive --disable-telemetry --local-files /tmp/netdata/netdata-latest.gz.run /tmp/netdata/sha256sums.txt | sudo tee -a /var/log/netdata-install.log

sudo systemctl stop netdata
sudo /etc/init.d/netdata stop

sudo mv /opt/netdata/etc/netdata/netdata.conf /opt/netdata/etc/netdata/netdata.conf-orig
NEW /opt/netdata/etc/netdata/netdata.conf

mkdir /var/log/netdata
chown netdata.netdata /var/log/netdata
mkdir /var/lib/netdata
chown netdata.netdata /var/lib/netdata
mkdir /var/cache/netdata
chown netdata.netdata /var/cache/netdata

sudo systemctl start netdata
sudo /etc/init.d/netdata start
```

```
[global]
  log directory = /var/log/netdata
  cache directory = /var/cache/netdata
  lib directory = /var/lib/netdata
  home directory = /var/cache/netdata
  debug log = /var/log/netdata/debug.log
  error log = /var/log/netdata/error.log
  access log = /var/log/netdata/access.log

#[registry]
#  enabled = no

[backend]
  enabled = yes
  destination = localhost:2003
  hostname = data
```

## SDR dependencies
```
sudo apt-get install cmake libusb-1.0-0-dev build-essential autoconf libtool pkg-config
```

### Install rtl-sdr
```
git clone git://git.osmocom.org/rtl-sdr.git
cd rtl-sdr
mkdir build
cd build
cmake -DINSTALL_UDEV_RULES=ON -DCMAKE_INSTALL_PREFIX=/opt/rtl-sdr ..
make
sudo make install
sudo ldconfig
```

### Install rtl_433
```
git clone https://github.com/merbanan/rtl_433
cd rtl_433
mkdir build
cd build
cmake -DCMAKE_INSTALL_PREFIX=/opt/rtl_433 -DLibRTLSDR_INCLUDE_DIR=/opt/rtl-sdr/include -DLIBRTLSDR_LIBRARY=/opt/rtl-sdr/lib/librtlsdr.a ..
make
sudo make install
```

## weewx
```
sudo apt update
sudo apt install python3-configobj
sudo apt install python3-pil
sudo apt install python3-serial
sudo apt install python3-usb
sudo apt install python3-pip
sudo apt install python3-cheetah
sudo apt install python3-ephem

sudo useradd --system weewx
sudo mkdir /etc/weewx
sudo mkdir /var/lib/weewx
sudo chown weewx.weewx /var/lib/weewx
sudo mkdir /var/log/weewx
sudo chown weewx.weewx /var/log/weewx
INSTALL /etc/weewx/sdr.conf
INSTALL /etc/weewx/gem.conf

cp weewx/util/init.d/weewx-multi /etc/init.d/weewx
```

/etc/default/weewx
```
WEEWX_INSTANCES="sdr gem"
WEEWX_USER=weewx
WEEWX_BINDIR=/opt/weewx/bin
WEEWX_CFGDIR=/etc/weewx
WEEWX_RUNDIR=/run/weewx
```

/usr/lib/tmpfiles.d/weewx.conf
```
d /run/weewx 0755 weewx weewx - -
```

/etc/logrotate.d/weewx
```
/var/log/weewx/*.log {
  weekly
  missingok
  rotate 52
  compress
  delaycompress
  notifempty
}
```

/etc/rsyslog.d/weewx.conf
```
# use this syntax for rsyslog in most modern distributions
:programname,isequal,"weewx-gem" /var/log/weewx/gem.log
:programname,isequal,"weewx-gem" stop
:programname,isequal,"weewx-sdr" /var/log/weewx/sdr.log
:programname,isequal,"weewx-sdr" stop
:programname,isequal,"weewx" /var/log/weewx/weewx.log
:programname,isequal,"weewx" stop
:programname,startswith,"wee_" /var/log/weewx/wee.log
:programname,startswith,"wee_" stop
```
```
/etc/init.d/rsyslog restart
```
Ensure the `weewx` user can read SDR device
```
sudo usermod -a -G plugdev weewx
```

