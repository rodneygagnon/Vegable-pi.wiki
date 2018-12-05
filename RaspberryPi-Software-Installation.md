## Raspbian Image Downloads
* [Raspbian OS](https://www.raspberrypi.org/downloads/raspbian/)

## Installation _(MacOS-based instructions)_
1. Download Raspbian Stretch Lite from the location above. _(We are currently using Version: November 2018, Release date: 2018-11-13, Kernel Version: 4.14)_
1. Use Disk Utility to reformat 64gb and higher Micro SD cards to MSDOS FAT32
1. Use [Etcher](https://www.balena.io/etcher/) to flash the image onto the Micro SD card
1. Enable ssh by creating an empty ssh file at the root of the MicroSD _(touch ssh)_
1. Setup WiFi for your network by creating a file at the root of the MicroSD card called _wpa_supplicant.conf_ with the following:
```
country=US
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev update_config=1
network={
    ssid="YourNetworkSSID"
    psk="Your Network's Passphrase"
    key_mgmt=WPA-PSK
}
```