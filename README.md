
# DOCKER NOTES:
--------------
### apt install docker.io
This command installs the Docker software on a Linux system using the Advanced Package
Tool (APT). It ensures that you have Docker installed and ready to use.
### docker ps
This command lists all the currently running Docker containers. It provides information such
as the container ID, image name, status, ports, etc., for the active containers.
### docker ps -a
Similar to the docker ps command, but it lists all containers, including those that are not
currently running. It provides a history of all containers that have been created.
### docker pull ubuntu
This command downloads the official Ubuntu Docker image from the Docker Hub repository.
It fetches the image and stores it locally on your system so that you can create containers
from it.
### docker images or docker image ls
This command lists all the Docker images that are available on your local system. These
images serve as the basis for creating containers.
### docker create --name ubuntu01 ubuntu
This command creates a new Docker container with the specified name ("ubuntu01") from
the "ubuntu" image. However, this container is not started yet.
### docker create ubuntu
Similar to the previous command, it creates a Docker container from the "ubuntu" image but
without specifying a name. Docker will automatically assign a random name to the
container
