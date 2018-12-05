# Github notes
## Install git
`sudo apt-get install git`
## Clone the repo on a dev rpi
`https://github.com/rodneygagnon/Vegable-pi.git`
## Configure service
### Set default user and get/set api keys
1.  Get MapBox Access Token for GeoLocation [HERE](https://www.mapbox.com)
1.  Get DarkSky API Key for weather [HERE](https://darksky.net/dev)
1. `mv ./config/sample-config.js ./config/config.js`
1. Set default user/email/password & Add MapBox and DarkSky Keys

```
mv sample-server.cert server.cert
mv sample-server.key server.key
```
```
Edit files to reflect config
```

## Docker notes
### Build, run and shutdown images
```
docker-compose build
docker-compose up
docker-compose down
```