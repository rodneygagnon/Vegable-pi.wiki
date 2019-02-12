## Raspbian Image Downloads
* [Raspbian OS](https://www.raspberrypi.org/downloads/raspbian/)

## Boot Installation _(MacOS-based instructions)_
1. Download Raspbian Stretch Lite from the location above. _(We are currently using Version: November 2018, Release date: 2018-11-13, Kernel Version: 4.14)_
1. Use Disk Utility to reformat 64gb and higher Micro SD cards to MSDOS FAT32
1. Use [Etcher](https://www.balena.io/etcher/) to flash the image onto the Micro SD card
1. Connect the RaspberryPi to a monitor and keyboard and login using default username and password _(user:pi, password:raspberry)_
1. run `raspi-config` to
    1. change default password
    1. set hostname
    1. set timezone
    1. enable ssh

## Services Installation
1. Update packages: `sudo apt-get update` && `sudo apt-get upgrade`
1. Install Netatalk to share files with MacOS: `sudo apt-get netatalk`
1. Install and disable Hostapd to create Wifi Access Point: `sudo apt-get install hostapd && sudo systemctl disable hostapd`
1. Install and disable Udhcpd to provide DHCP: `sudo apt-get install udhcpd && sudo systemctl disable udhcpd`

## Services Configuration
1. Add `DAEMON_CONF="/etc/hostapd/hostapd.conf"` to _/etc/default/hostapd_
1. Comment out `DHCPD_ENABLED="no"` in _/etc/default/udhcpd_

## Node Installation
1. Install Node from Nodesource
    1. `curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -`
    1. `sudo apt-get install -y nodejs`

## Docker Installation
1. Install and configure Docker as non-root user
    1. `curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh`
    1. `sudo usermod -aG docker pi` _(Must log out and back in for setting to take effect)_
1. Install docker-compose: `sudo apt-get install docker-compose`