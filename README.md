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

## Container Lifecycle (Start Containers)

### docker start (using container name)
```bash
docker start dreamy_liskov
```
Starts a Docker container using its **container name**.  
The container must already exist (created earlier).

### docker start (using container ID)
```bash
docker start 5706093ca838
```
Starts a Docker container using its **container ID**.  
This is useful when container names are long or unknown.

---

## Image Management (Additional Image)

### docker pull alpine
```bash
docker pull alpine
```
Downloads the official **Alpine Linux** image from Docker Hub.  
Alpine images are lightweight and commonly used for minimal containers.

---

## Running Containers

### docker run -itd --name ubuntu03 ubuntu
```bash
docker run -itd --name ubuntu03 ubuntu
```
Creates and starts a new container named `ubuntu03` from the Ubuntu image.

Flags used:
- `-i` → Interactive mode  
- `-t` → Allocate terminal  
- `-d` → Detached mode (runs in background)

---

## Execute Commands Inside Container

### docker exec -it ubuntu03 /bin/bash
```bash
docker exec -it ubuntu03 /bin/bash
```
Executes `/bin/bash` inside the running container `ubuntu03`  
and opens an interactive shell session.

---

## Image Inspection

### docker history ubuntu
```bash
docker history ubuntu
```
Displays the **layer-by-layer history** of the Ubuntu image.  
Shows how the image was built and the commands used at each layer.

---

## Docker System Information

### docker info
```bash
docker info
```
Displays detailed Docker system information such as:
- Number of containers and images
- Storage driver
- Runtime details
- System-wide configuration
## Image Search & Removal

### docker search
```bash
docker search <image_name>
```
Searches Docker Hub for images matching the specified name or keyword.  
Returns a list of available images that can be pulled and used.

### docker rmi
```bash
docker rmi <image_name:tag>
```
Removes a specific Docker image from the local system.  
You can specify the image name and tag to uniquely identify the image.

### docker rmi -f
```bash
docker rmi <image_name:tag> -f
```
Forcefully removes a Docker image even if it is currently used by containers.  
⚠️ Use with caution as it may cause data loss.

---

## Container Lifecycle (Stop & Remove)

### docker stop
```bash
docker stop <container_name>
```
Stops a running Docker container gracefully, allowing processes inside  
the container to shut down properly.

### docker rm
```bash
docker rm <container_name>
```
Deletes a stopped Docker container along with its filesystem and metadata.

---

## Docker Monitoring & Interaction

### docker events
```bash
docker events
```
Monitors Docker events in real time.  
Displays events such as container start, stop, image pull, and delete.

### docker attach
```bash
docker attach <container_name>
```
Attaches your terminal to a running container’s standard input and output.  
Useful for observing logs or interacting with foreground processes.
## Execute Commands Inside Containers

### docker exec
```bash
docker exec <container_name> <command>
```
Executes a specific command inside a **running Docker container**.  
Useful for running one-off commands without attaching to the container’s terminal.

---

## Container & Image Inspection

### docker inspect
```bash
docker inspect <container_name_or_id>
```
Retrieves detailed information about a Docker container or image in **JSON format**.  
Includes configuration, networking, volumes, environment variables, and more.

### docker image inspect
```bash
docker image inspect <image_name_or_id>
```
Displays detailed metadata of a Docker image, including layers, labels,  
image size, and build information.

---

## Bulk Container Operations

### Start all containers
```bash
docker start $(docker ps -a -q)
```
Starts **all stopped Docker containers**.

Explanation:
- `docker ps -a -q` → Lists all container IDs  
- `$(...)` → Passes the IDs to `docker start`

---

### Stop all containers
```bash
docker stop $(docker ps -a -q)
```
Stops **all running Docker containers** using their container IDs.

---

### Remove all containers
```bash
docker rm $(docker ps -a -q)
```
Removes **all stopped Docker containers** from the system.

---

## Docker Network & Volume Inspection

### docker network inspect
```bash
docker network inspect <network_name_or_id>
```
Displays detailed information about a Docker network, including:
- Network configuration
- Connected containers
- IP addressing details

### docker volume inspect
```bash
docker volume inspect <volume_name_or_id>
```
Shows detailed information about a Docker volume such as:
- Mount points
- Driver details
- Usage by containers

---

## Notes on docker exec
- Used to run commands inside a running container
- Does not require attaching to the container terminal
- Commonly used for debugging and administration
## Attach to Running Containers

### docker attach
```bash
docker attach <container_name>
```
Attaches your terminal to an **already running container’s interactive terminal**.  
Allows you to interact directly with the processes running inside the container.

---

## Running Containers with Port Mapping

### docker run -d -p 8080:80 --name web01 nginx
```bash
docker run -d -p 8080:80 --name web01 nginx
```
Creates and runs a Docker container using the **Nginx** image.

Explanation of flags:
- `docker run` → Creates and starts a container
- `-d` → Detached mode (runs in background)
- `-p 8080:80` → Maps host port `8080` to container port `80`
- `--name web01` → Assigns a custom container name
- `nginx` → Official Nginx image from Docker Hub

---

# ================================
# 🔹 SYSTEM ARCHITECTURE STYLES
# ================================

## Monolithic Architecture
In a monolithic architecture, the entire application is built as a **single, tightly coupled unit**.  
All components are bundled together and deployed as one application.

## Service-Oriented Architecture (SOA)
SOA is an architectural style where applications are composed of **loosely coupled services**.  
Each service provides specific functionality and can be reused by other services.

## Microservices Architecture
Microservices architecture breaks an application into **small, independent services**.  
Each service:
- Is independently deployable
- Can scale separately
- Communicates using lightweight protocols

---

# ================================
# 🔹 DOCKER NETWORKING
# ================================

## Docker Network Commands

### List all networks
```bash
docker network ls
```
Lists all Docker networks available on the host system.

### Inspect a network
```bash
docker network inspect <network_name>
```
Displays detailed information about a Docker network, including connected containers.

---

## Default Docker Network Drivers
By default, Docker provides three network drivers:
- `bridge`
- `host`
- `none`

---

## Bridge Network (docker0)

- The default Docker network is called **bridge**
- On the host system, it appears as the `docker0` interface
- Containers attached to the same bridge network can communicate with each other
- Containers on different networks are isolated

### Run Nginx container on default bridge network
```bash
docker run -dit --name nginx nginx:latest
```

### Inspect bridge network
```bash
docker network inspect bridge
```

---

## Container Communication on Bridge Network

### Create two test containers
```bash
docker run -dit --name srv1 centos
docker run -dit --name srv2 centos
```
Both containers are attached to the default **bridge network**  
and can communicate with each other internally.

---
# ================================
# 🔹 DOCKER NETWORKING – BRIDGE & HOST
# ================================

## Inspect Container IP Addresses

### Get container IP address
```bash
docker inspect srv1 | jq -r '.[0].NetworkSettings.IPAddress'
docker inspect srv2 | jq -r '.[0].NetworkSettings.IPAddress'
```
Retrieves the IP address assigned to containers running on the **default bridge network**.

---

## Container Communication Using IP

### Ping container using IP address
```bash
docker exec -it srv1 ping 172.17.0.3
```
Containers on the **same default bridge network** can communicate  
with each other using **IP addresses**.

---

## Container Communication Using Names (Default Bridge)

### Try pinging using container name
```bash
docker exec -it srv1 ping srv2
```

Output:
```text
ping: bad address 'srv2'
```

Conclusion:
- Containers can communicate using **IP addresses**
- **Container name resolution does NOT work** on the default bridge network
- Default bridge **does not support service discovery**

---

# ================================
# 🔹 USER-DEFINED BRIDGE NETWORK
# ================================

## Create Custom Bridge Networks

### Create first bridge network
```bash
docker network create my_bridge1 --driver bridge
```

### Create second bridge network
```bash
docker network create my_bridge2 --driver bridge
```

---

## Run Containers on Custom Bridge Network

### Attach containers to my_bridge1
```bash
docker run -dit --name srv10 --network=my_bridge1 centos
docker run -dit --name srv11 --network=my_bridge1 centos
```

### Attach containers to my_bridge2
```bash
docker run -dit --name srv20 --network=my_bridge2 centos
docker run -dit --name srv21 --network=my_bridge2 centos
```

---

## Test Service Discovery (User-defined Bridge)

### Ping using container names
```bash
docker exec -it srv10 ping srv11
docker exec -it srv11 ping srv10

docker exec -it srv20 ping srv21
docker exec -it srv21 ping srv20
```

Conclusion:
- **User-defined bridge networks support automatic service discovery**
- Containers can communicate using **container names**
- Default bridge does NOT support this feature

---

## Key Takeaway
> If you need **service discovery**,  
> ❌ Do NOT use default bridge  
> ✅ Always create a user-defined bridge network

---

# ================================
# 🔹 CONNECTING BRIDGE NETWORKS
# ================================

## View Firewall Rules
```bash
iptables -L
```

## Allow Traffic Between Bridge Networks

> Get correct subnet IPs using:
```bash
docker network inspect <network_name>
```

### Add iptables rules
```bash
iptables -I FORWARD -s 172.24.131.0/24 -d 172.24.132.0/24 -j ACCEPT
iptables -I FORWARD -d 172.24.131.0/24 -s 172.24.132.0/24 -j ACCEPT
```

---

## Test Cross-Network Communication (Using IP)

```bash
docker exec -it srv10 ping <ip_of_srv11>
docker exec -it srv11 ping <ip_of_srv10>

docker exec -it srv20 ping <ip_of_srv21>
docker exec -it srv21 ping <ip_of_srv20>
```

Containers from different bridge networks  
can communicate **only after firewall rules are updated**.

---

# ================================
# 🔹 HOST NETWORK
# ================================

## Host Network Characteristics
- No network isolation between host and container
- Container uses host’s network stack
- No separate container IP
- No NAT (better performance)
- Port conflicts can occur

---

## Example: Nginx on Bridge Network

### Expose port in Dockerfile
```dockerfile
EXPOSE 80
```

### Run container with port mapping
```bash
docker run -dit -p 8080:80 nginx:latest
```

Access using:
```text
http://<docker_host_ip>:8080
```

---

## Example: Nginx on Host Network

### Run container using host network
```bash
docker run -dit --name nginx01 --network host -p 8080:80 nginx:latest
```

Warning:
```text
WARNING: Published ports are discarded when using host network mode
```

### Re-run without port publishing
```bash
docker run -dit --name nginx01 --network host nginx
```

Access using:
```text
http://<docker_host_ip>
```

---

## Port Conflict Example

### Run httpd container on host network
```bash
docker run -dit --name httpd01 --network host httpd
```

Result:
- Only **one container** can use port 80 at a time
- If nginx is running, httpd will not be accessible

### Switch services
```bash
docker stop nginx01
docker start httpd01
```

Now `httpd01` responds on:
```text
http://<docker_host_ip>
```

---

## Host Network Limitations
- No container IP
- No port mapping
- No isolation
- Only one service per port

Best used when **performance is critical** and  
network isolation is not required.

---

