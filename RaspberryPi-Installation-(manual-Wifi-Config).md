## Raspbian Image Downloads
* [Raspbian OS](https://www.raspberrypi.org/downloads/raspbian/)

## Boot Installation _(MacOS-based instructions)_
1. Download Raspbian Stretch Lite from the location above. _(We are currently using Version: November 2018, Release date: 2018-11-13, Kernel Version: 4.14)_
1. Use Disk Utility to reformat 64gb and higher Micro SD cards to MSDOS FAT32
1. Use [Etcher](https://www.balena.io/etcher/) to flash the image onto the Micro SD card
1. Connect the RaspberryPi to a monitor and keyboard and login using default username and password _(user:pi, password:raspberry)_
1. run `sudo raspi-config` to
    1. change default password
    1. set hostname
    1. set timezone
    1. enable ssh
    1. setup WiFi

```
NOTE: Enabling ssh and setting up WiFi can also be done by creating the ssh and wpa_supplicant.conf files on the Micro SD.
wpa_supplicant.conf should contain:`

ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US
    
network={
    ssid="<YOUR WIFI NETWORK>"
    psk="<YOUR PASSPHRASE>"
}
```

## Services Installation
1. Update packages: `sudo apt-get update` && `sudo apt-get upgrade`
1. Install Netatalk to share files with MacOS: `sudo apt-get install netatalk`

## Docker Installation
1. Install and configure Docker as non-root user
    1. `curl -fsSL get.docker.com -o get-docker.sh && sh get-docker.sh`
    1. `sudo usermod -aG docker pi` _(Must log out and back in for setting to take effect)_
1. Install docker-compose: `sudo apt-get install docker-compose`