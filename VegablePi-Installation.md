# Get the code
## Install git and clone the repo
```
sudo apt-get install git
git clone https://github.com/rodneygagnon/Vegable-pi.git
```

# Configure the service
### Set default user and get/set api keys
1. Get MapBox Access Token for GeoLocation [HERE](https://www.mapbox.com)
1. Get DarkSky API Key for weather [HERE](https://darksky.net/dev)
1. `mv ./config/sample-config.js ./config/config.js`
1. Set default user/email/password & Add MapBox and DarkSky Keys in `./config/config.js`
1. Set TZ in .env. Currently, `TZ='America/Los_Angeles'`
### Generate SSL certificate and remove temporary files
```
cd ./config
openssl req -x509 -newkey rsa:2048 -keyout keytmp.pem -out server.cert -days 365
openssl rsa -in keytmp.pem -out server.key
rm keytmp.pem sample-server.cert sample-server.key
```

# Build and test the service
## Build VegablePi test image and run it
All tests should succeed.

_Please note, tests are just rudimentary and for sanity checking at this time. They will be expanded to more fully guarantee that the service will operate as expected before installing a unit into a production environment._
```
docker-compose -f dc-pi-build.yml build
docker-compose -f dc-pi-test.yml up
docker-compose -f dc-pi-test.yml down
```

# Publish tested VegablePi image
## Upload an image to the docker hub
```
docker tag <IMAGE ID> vegable/vegable-pi
docker login --username=<username>
docker push vegable/vegable-pi
```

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