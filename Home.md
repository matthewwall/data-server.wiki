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
/etc/cron.d/dyndns
```
3,8,13,18,23,28,33,38,43,48,53,58 * * * * root /usr/bin/wget --no-check-certificate -q -O - https://freedns.afraid.org/dynamic/update.php?XXX >> /var/log/dyndns/dyndns.log 2>&1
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

## nginx

Use nginx as primary web server.  This will be a reverse proxy for other services on this machine that also provide a web interface.  Modify the index file as appropriate, for example with links to various subsystems.
```
sudo apt install nginx
sudo rm /var/www/html/index.nginx-debian.html
sudo emacs /var/www/html/index.html
```

