# Docker Commands

## 🔹 Basic Commands

* ***docker --version*** : Check installed Docker version
* ***docker info*** : Show system-wide Docker information
* ***docker help*** : List all available Docker commands

---

## 🔹 Images

* ***docker pull \<image\>*** : Download an image from registry (like DockerHub) to your local machine.
* ***docker pull \<image\>:version*** : If we dont mention version the latest image will be downloaded.
* ***docker images*** : List all images which are pulled and built in the docker host.
* ***docker rmi \<image\>*** : Remove an image
* ***docker rmi -f \<image\>*** : Forcefully remove an image
* ***docker build -t \<name\> .*** : Build image from Dockerfile
* ***docker build -f <filename> -t <image-name> .*** : To build an image from a specific Dockerfile when you have several in the same folder, you use the -f (or --file) flag to tell Docker exactly which one to use
* ***docker tag <source_image> <target_image>*** : Create a new tag (alias) for an existing image.
* ***docker push \<image\>*** : Push image to registry (like DockerHub).
* ***docker inspect \<image\>*** : Show detailed information about an image
* ***docker history \<image\>*** : Show image layer history
* ***docker save -o \<file.tar\> \<image\>*** : Save image to tar file
* ***docker load -i \<file.tar\>*** : Load image from tar file

---

## 🔹 Run (Container Creation & Execution)

* ***docker run \<image\>*** : Run a container
* ***docker run -it \<image\>*** : Gives interactive terminal inside container (like CMD).
* ***docker run -it \<cont_ID\> /bin/sh***  or  ***docker run -it \<cont_ID\> /bin/bash*** : It is used to open **CMD** inside a running container. Both are used to open a **CMD** interface within a docker container. _bash_ gives you a bash shell, while _sh_ provides a more basic shell.
* ***docker run -d \<image\>*** : Run container in background.

  * ***Attached Mode :*** Runs in foreground, stops when terminal exits.  
  * ***Detached Mode :*** Runs in background, keeps running after exit.

* ***docker run -p <host_port>:<container_port> <image>*** : Maps a port from your machine (host) to the container. Example: ***docker run -p 8080:80 <image>*** → access app on localhost:8080 (mapped to container’s port 80).
* ***docker run -p <host_port> <image>*** : Let docker choose the host port random.
* ***docker run --name \<name\> \<image\>*** : Assign name to container

* ***docker run -v \<volume\>:\<path\> \<image\>*** : Named Mount volume
* ***docker run -v \<host_path\>:\<container_path\> \<image\>*** : Bind mount host directory

---

## 🔹 Containers

* ***docker ps*** : List running containers
* ***docker ps -a*** : List all containers
* ***docker ps -l*** : Show the latest container
* ***docker ps -n*** : List the no.of display containers.

* ***docker stop \<container\>*** : Stop a container
* ***docker start \<container\>*** : Start a stopped container
* ***docker restart \<container\>*** : Restart container
* ***docker rm \<container\>*** : Remove container
* ***docker rename \<old_name\> \<new_name\>*** : Rename a container
* ***docker pause \<container\>*** : Pause container processes
* ***docker unpause \<container\>*** : Resume paused container
* ***docker kill \<container\>*** : Force stop a container
* ***docker inspect \<container\>*** : Detailed info about container
* ***docker wait \<container\>*** : Wait until container stops
* ***docker update \<container\>*** : Update container resource limits

---

## 🔹 Logs & Monitoring

* ***docker logs \<container\>*** : View logs
* ***docker stats*** : Show live resource usage
* ***docker top \<container\>*** : Show running processes
* ***docker logs -f \<container\>*** : Follow logs in real-time
* ***docker events*** : Show real-time Docker events
* ***docker inspect --format='{{.State.Status}}' \<container\>*** : Get container status

---

## 🔹 Volumes

* ***docker volume create \<name\>*** : Create volume
* ***docker volume ls*** : List volumes
* ***docker volume rm \<name\>*** : Remove volume
* ***docker volume prune*** : Remove all unused volume.
* ***docker volume inspect \<volume\>*** : Which container using which volume.
* ***docker volume prune -f*** : Force remove unused volumes

---

## 🔹 Networks

* ***docker network ls*** : List networks
* ***docker network create \<name\>*** : Create network
* ***docker network rm \<name\>*** : Remove network
* ***docker network inspect \<name\>*** : Inspect network. Which container using which network
* ***docker network create --driver \<driver\> \<name\>*** : Create network
* ***docker network connect \<network\> \<container\>*** : Connect container to network
* ***docker network disconnect \<network\> \<container\>*** : Disconnect container from network

---

## 🔹 Cleanup

* ***docker system prune*** : Remove unused data
* ***docker container prune*** : Remove stopped containers
* ***docker image prune*** : Remove unused images

---

## 🔹 Docker Compose (Bonus - Important)

* ***docker-compose up*** : Start services from docker-compose.yml
* ***docker-compose up -d*** : Run in detached mode
* ***docker-compose down*** : Stop and remove containers
* ***docker-compose build*** : Build services
* ***docker-compose ps*** : List running services

---

# Docker Daemon

Docker daemon also known as dockerd, is a persistent background process that runs on the host OS and is a core component of the Docker Engine. It is responsible for managing all docker objects, including images, containers, networks and volumes.

***Docker itself doesnot have server inside. It uses client server architecture you interact with the docker daemon (the server) through the Docker client. The daemon then manages your container.***