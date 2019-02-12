# Get the code
## Install git and clone the repo
```
sudo apt-get install git
mkdir ~/vegable
cd ~/vegable
git clone https://github.com/rodneygagnon/Vegable-pi.git
git clone https://github.com/rodneygagnon/Vegable-wifi-pi.git
```
# Configure the Wifi AP service
Copy the hostapd and udhcp configuration files
1. `sudo cp ~/vegable/Vegable-wifi-pi/config/hostapd.conf /etc/hostapd/hostapd.conf`
1. `sudo cp ~/vegable/Vegable-wifi-pi/config/udhcpd.conf /etc/udhcp.conf`

# Configure the service
### Set default user and get/set api keys
1. Get MapBox Access Token for GeoLocation [HERE](https://www.mapbox.com)
1. Get DarkSky API Key for weather [HERE](https://darksky.net/dev)
1. `mv ./config/sample-config.js ./config/config.js`
1. Set default user/email/password & Add MapBox and DarkSky Keys in `./config/config.js`
1. Set TZ in .env. Currently, `TZ='America/Los_Angeles'`

# Run the Wifi AP Service
1. `cd ~vegable/Vegable-wifi-pi`
1. `npm install`
1. `sudo node app.js`

# Run the latest built service image
## Download and run the latest image from docker hub
The docker-compose file will download the latest vegable/vegable-pi image to run
```
docker-compose -f dc-pi-up.yml up {-d}

  ... include -d for detached mode
  ... the service will restart on boot
```

## Run Watchtower to automatically update VegablePi images from the docker hub.
Watchtower will poll docker hub for new images ever 5 minutes (300 seconds). Use the -i <seconds> to change the poll interval
```
docker run -d --name watchtower --restart always \
  -v /var/run/docker.sock:/var/run/docker.sock v2tec/watchtower:armhf-latest \
  vegable/vegable-pi
```

## Shutdown VegablePi image
```
docker-compose -f dc-pi-up.yml down
```