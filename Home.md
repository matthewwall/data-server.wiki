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

# get rid of useless spewage
sudo mv /etc/motd /etc/motd-orig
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
