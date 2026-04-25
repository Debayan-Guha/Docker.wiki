# Docker Commands

## 🔹 Basic Commands

* **docker --version :** Check installed Docker version
* **docker info :** Show system-wide Docker information
* **docker help :** List all available Docker commands

---

## 🔹 Images

* **docker pull <image> :** Download an image from registry (like DockerHub) to your local machine.
* **docker images :** List all images which are pulled and build in the docker host.
* **docker rmi <image> :** Remove an image
* **docker build -t <name> . :** Build image from Dockerfile
* **docker tag <image> <new_name> :** Tag/rename an image
* **docker push <image> :** Push image to registry (like DockerHub).

---

## 🔹 Containers

* **docker run <image> :** Run a container
* **docker run -it <image> :** Run interactive container
* **docker run -d <image> :** Run container in background
* **docker run -p 8080:80 <image> :** Port mapping
* **docker run --name <name> <image> :** Assign name to container

* **docker ps :** List running containers
* **docker ps -a :** List all containers

* **docker stop <container> :** Stop a container
* **docker start <container> :** Start a stopped container
* **docker restart <container> :** Restart container
* **docker rm <container> :** Remove container

---

## 🔹 Logs & Monitoring

* **docker logs <container> :** View logs
* **docker stats :** Show live resource usage
* **docker top <container> :** Show running processes

---

## 🔹 Execution

* **docker exec -it <container> bash :** Access container shell
* **docker attach <container> :** Attach to running container

---

## 🔹 Volumes

* **docker volume create <name> :** Create volume
* **docker volume ls :** List volumes
* **docker volume rm <name> :** Remove volume
* **docker run -v <volume>:<path> <image> :** Mount volume

---

## 🔹 Networks

* **docker network ls :** List networks
* **docker network create <name> :** Create network
* **docker network rm <name> :** Remove network
* **docker network inspect <name> :** Inspect network

---

## 🔹 Cleanup

* **docker system prune :** Remove unused data
* **docker container prune :** Remove stopped containers
* **docker image prune :** Remove unused images