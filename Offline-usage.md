To deploy Printstat on the server without internet access you have to prepare:
1. Docker images for [docker load](https://docs.docker.com/engine/reference/commandline/load/) ([See docker save](https://docs.docker.com/engine/reference/commandline/save/))

To extract the image on target system use command (for each image):

`docker load < postgres.tar.gz`

2. Docker-compose binary
https://docs.docker.com/compose/install/

For example:
https://github.com/docker/compose/releases/download/v2.5.0/docker-compose-linux-x86_64

3. Docker-compose resources from this repo

https://github.com/nicotechru/printstat/archive/refs/heads/main.zip

