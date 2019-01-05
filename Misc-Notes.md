# Testing on Mac

Because we are running in a docker container, the code can be developed and tested on a Mac.
1. Install Docker for Mac [Instructions can be found here](https://docs.docker.com/docker-for-mac/install/)

`The instructions below are very similar to running on an actual rPi with the exception of the docker files.`

# Build and test the service (on rPi)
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

# Test the service (on Mac)
## Build VegablePi test image and run it
All tests should succeed.

_Please note, tests are just rudimentary and for sanity checking at this time. They will be expanded to more fully guarantee that the service will operate as expected before installing a unit into a production environment._
```
docker-compose -f dc-mac-test.yml build
docker-compose -f dc-mac-test.yml up
docker-compose down
```

# Run the service
## Build VegablePi image and run it
```
docker-compose -f dc-mac.yml build
docker-compose -f dc-mac.yml up {-d}

  ... include -d for detached mode
```
## Shutdown VegablePi image
```
docker-compose -f dc-mac.yml down
```