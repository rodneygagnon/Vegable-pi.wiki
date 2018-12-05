# Get the code
## Install git
`sudo apt-get install git`
## Clone the repo on a dev rpi
`https://github.com/rodneygagnon/Vegable-pi.git`

# Configure the service
### Set default user and get/set api keys
1. Get MapBox Access Token for GeoLocation [HERE](https://www.mapbox.com)
1. Get DarkSky API Key for weather [HERE](https://darksky.net/dev)
1. `mv ./config/sample-config.js ./config/config.js`
1. Set default user/email/password & Add MapBox and DarkSky Keys
1. Generate SSL certificate and remove temporary files
```
cd ./config
openssl req -x509 -newkey rsa:2048 -keyout keytmp.pem -out server.cert -days 365
openssl rsa -in keytmp.pem -out key.pem
rm keytmp.pem sample-server.cert sample-server.key
```

# Run the service
## Build VegablePi image and run it
```
docker-compose build
docker-compose up
```
## Shutdown VegablePi image
```
docker-compose down
```