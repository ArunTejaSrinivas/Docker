# DOCKER NOTES
--------------

## Install Docker

### apt install docker.io
```bash
sudo apt install docker.io
```
This command installs Docker on a Linux system using APT. It ensures Docker Engine is installed and ready to use.

---

## Container Listing

### docker ps
```bash
docker ps
```
Lists all currently running Docker containers with details like container ID, image, status, and ports.

### docker ps -a
```bash
docker ps -a
```
Lists all Docker containers including stopped and exited containers.

---

## Image Management

### docker pull ubuntu
```bash
docker pull ubuntu
```
Downloads the official Ubuntu image from Docker Hub and stores it locally.

### docker images
```bash
docker images
```
or
```bash
docker image ls
```
Lists all Docker images available on the local system.

---

## Container Creation

### docker create --name ubuntu01 ubuntu
```bash
docker create --name ubuntu01 ubuntu
```
Creates a Docker container named `ubuntu01` from the Ubuntu image but does not start it.

### docker create ubuntu
```bash
docker create ubuntu
```
Creates a container from the Ubuntu image and assigns a random name automatically.
