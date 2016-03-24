## PREREQUISITES

### Hardware

You need one or two hosts with a number of spare disks to assign to OpenvStorage. 

### Install docker

For example, on Ubuntu 14.04:
```
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D
  
echo 'deb https://apt.dockerproject.org/repo ubuntu-trusty main' | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt-get update -qq
sudo apt-get purge lxc-docker
sudo apt-get install -y docker-engine
```

### Install weave networking
```
sudo curl -L git.io/weave -o /usr/local/bin/weave
sudo chmod a+x /usr/local/bin/weave
```

## PREPARING
### Fetching/installing the docker image
```
wget http://fileserver.openvstorage.com/Engineering/docker/ovshc_unstable_img.tar.gz
gzip -dc ovshc_unstable_img.tar.gz | docker load
```
This needs to be done on all hosts!

### Fetch the ovscluster.sh script
```
wget https://github.com/openvstorage/docker-tools/raw/master/hyperconverged/ovscluster.sh
wget https://github.com/openvstorage/docker-tools/blob/master/hyperconverged/openvstorage_preconfig.template
chmod +x ovscluster.sh
```
This needs to be done on all hosts!
(alternative: clone the repo)

## INSTALLING/RUNNING THE CLUSTER
**NOTE:** you need a free IP range for the weave network. We use 10.250.0.0/16 as an example here.

### First host
```
weave launch --ipalloc-range 10.250.0.0/16
./ovscluster.sh create ovshc1 10.250.0.1/16
```
You'll get a bash shell inside the first container. Do not exit as otherwise things will be removed again!

### Second host
```
weave launch --ipalloc-range 10.250.0.0/16 \<IP_OF_FIRST_HOST\>
./ovscluster.sh join ovshc2 10.250.0.2/16
```
Again you'll get a bash shell inside the container. Do not exit as otherwise things will be removed again! 

### GUI

Open **https://\<IP_OF_FIRST_HOST\>** to open the GUI. Refer to the OpenvStorage documentation on how to proceed
from here.

## CLEANUP
* exit the bash shells will cleanup the containers
* stop weave network via:
```
weave stop && weave reset
```