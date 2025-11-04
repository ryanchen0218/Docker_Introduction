# Docker Summary

---

## Table of Contents

Docker Summary
* What is Docker
* Docker vs Traditional Virtualization
* Why use Docker
* Simpler Management

Docker Basic Concept
* Image
* Container
* Repository

Docker Image
* How Docker Use Images
* Obtain Images
* Listing Local Image
* Create Images
* Dockerfile Syntax & Building Images
* Using the New Image
* Tagging Images
* Uploading Images
* Saving and Loading Images
* Removing Local Images
* How Docker Images Work

Docker Container
* Starting Containers 
* Create and Start New Container
* What Happens Behind the Scenes 
* Container Resource Efficiency
* Running Containers in Daemon Mode
* Terminating Containers
* Exporting and Importing Containers
* Deleting Containers

Docker Repository
* Docker Hub
* Basic Operations
* Private Repository
* Using Private Repository
* Repository Configuration File

Docker Data Management
* Data Volumes
* Data Volume Containers
* Backup & Restore

Docker Networking
* External Access to Containers
* Docker Container Linking

Docker Advanced Networking
* Docker Bridge
* Virtual Ethernet Pairs
* Network Communication
* DNS Settings
* Access Control
* Port Mapping Implementation in Docker
* Docker Bridge Network Configuration
* Editing Network Configuration Files in Containers

Docker Advanced Use Cases
* Creating a P2P Connection
* Using Supervisor to Manage Programs
* Building a Tomcat / WebLogic Cluster
* Connecting Containers Across Multiple Physical Hosts (Exposing Containers to a Real Network)
* Standardizing Development, Testing, and Production Environments

Security
* Kernel Namespaces
* Control Groups (cgroups)
* Docker Daemon Protection
* Linux Capabilities
* Additional Security Features
* Summary

Dockerfile
* Basic Structure
* Common Instructions
* Building Docker Images
* Reconstructing a Dockerfile from an Image

Docker Architecture and Core Technologies
* Virtual Machines vs. Containers
* Linux Virtualization Mechanisms
* Containers: Lightweight Isolation
* Docker Architecture and Namespaces
* Control Groups (cgroups)
* Union File System (UnionFS)
* Container Formats
* Docker Network Implementation

Docker Command Reference
* Basic Syntax
* Common Option
* Key Docker Commands
* A diagram to summarize Docker commands

---

# Docker Introduction

## What is Docker?

Docker is an open-source project launched in early 2013, originally as an internal project at dotCloud. Built using Google's Go language, it later joined the Linux Foundation under the Apache 2.0 license, with source code maintained on GitHub.

**Key Points:**
1. After going open-source, Docker gained widespread attention, leading dotCloud to rebrand as Docker Inc
2. Major adoption by industry leaders: Redhat integrated it into RHEL 6.5, and Google uses it extensively in their PaaS products
3. Goal: Implement lightweight operating system virtualization solutions
4. Technology: Built on Linux Container (LXC) technology with additional abstraction layers that simplify container management for users

## Docker vs Traditional Virtualization:

Docker operates at the OS level, using the host's operating system directly, making it faster and more lightweight than traditional virtualization, which operates at the hardware level. Users can operate Docker containers as easily as running lightweight virtual machines.

![Architectural comparison diagram showing traditional VM structure versus Docker container structure. VMs stack Guest OS and bins/libs for each app, while Docker containers share the host OS and Docker Engine, resulting in a more efficient architecture](./VM_vs_Docker.png "This is a image which shows the difference between VM and Docker.")


# Why Use Docker?

**Key Advantages: Over Traditional Virtualization**

1. Speed & Resource Efficiency
- Startup time: Seconds (vs. minutes for VMs)
- High resource utilization: Can run thousands of containers simultaneously on one host
- Minimal overhead: Containers consume almost no extra system resources beyond the application itself
- Example: Running 10 applications requires 10 VMs traditionally, but only 10 isolated containers with Docker

2. Faster Delivery & Deployment
- "Build once, run anywhere" philosophy ideal for DevOps
- Developers create standardized images for development containers
- Operations teams can directly deploy the same container to production
- Rapid container creation enables quick application iteration
- Full process visibility helps teams understand application architecture and workflow

3. More Efficient Virtualization
- Operates at the kernel level without requiring additional virtualization support
- Achieves higher performance and efficiency than traditional VMs

4. Easy Migration & Scaling
- Platform-agnostic: Runs on physical machines, VMs, public/private clouds, PCs, and servers
- Seamless application portability across different platforms
- Compatibility enables effortless migration between environments

## Simpler Management

**Efficient Update Process:**
- Minor modifications replace previously extensive update work
- All changes are distributed and updated incrementally
- Enables automated and efficient management with minimal effort

**Comparison: Containers vs. Traditional Virtual Machines**

| Feature | Container | Virtual Machine |
|---------|-----------|-----------------|
| Startup | Seconds | Minutes |
| Hard Disk Capacity | Typically MB | Typically GB |
| Performance | Near-native | Slower |
| System Support | Supports 1000+ containers per machine | Typically dozens |

**Key Takeaway:** 
Containers are significantly lighter, faster, and more efficient than traditional VMs in terms of startup time, storage footprint, performance, and density.

---

# Docker Basic Concepts

Docker consists of three fundamental concepts:

1. Image - Template/blueprint for containers
2. Container - Running instance of an image
3. Repository - Storage for images

Understanding these three concepts means understanding Docker's entire lifecycle.

## Docker Image

**Brief:**
An image can contain a complete Ubuntu operating system environment with only Apache or other user-required applications installed.

**Purpose:**
Images are used to create Docker containers.

**Creating & Obtaining Images:**
- Docker provides a simple mechanism to create new images or update existing ones
- Users can directly download pre-made images from others for immediate use

**Key Point:** 
Images serve as blueprints that can be easily created, shared, and reused.


## Docker Container

**Brief:**
A container is a running instance created from an image.

**Purpose:**
Docker uses containers to run applications.

**Operations:**
Containers can be started, stopped, and deleted. Each container is isolated from others, ensuring a secure platform.

**Think of it as:**
A lightweight Linux environment (including root user privileges, process space, user space, and network space) with applications running inside it.

**Key Technical Note:**
- Images are read-only
- When a container starts, it creates a writable layer on top as the uppermost layer

**Summary:** 
Containers are isolated, executable instances of images with their own runtime environment and a writable layer for changes.


## Docker Repository

**Brief:**
A repository is a centralized location for storing image files.

**Structure:**
- Registry Server hosts multiple repositories
- Each repository contains multiple images
- Each image has different tags

**Types:**

1. Public Repository:
   - Docker Hub: The largest public repository with vast image collections
   - Regional options (e.g., Docker Pool in China) provide faster, more stable access for local users

2. Private Repository:
   - Users can set up private repositories on local networks

**Workflow:**
- Push: Upload your created images to public or private repositories
- Pull: Download images from repositories to use on other machines

**Analogy:**
Docker repositories work like Git - think of the Registry Server as GitHub (a hosting service for repositories).

**Key Point:** 
Repositories enable easy sharing and distribution of Docker images across different machines and teams.

---

# Docker Images 

## How Docker Uses Images:
- Docker requires the corresponding image to exist locally before running a container
- If the image doesn't exist locally, Docker automatically downloads it from an image repository 

## Obtaining Images

**Basic Command:**
Use `docker pull` to download images from repositories.

**Example: Download Ubuntu 12.04**
```bash
$ sudo docker pull ubuntu:12.04
Pulling repository ubuntu
ab8e2728644c: Pulling dependent layers
511136ea3c5a: Download complete
5f0ffaa9455e: Download complete
a300658979be: Download complete
...
```

**How It Works:**
- The download process displays information for each layer of the image
- This command is equivalent to:
  ```bash
  $ sudo docker pull registry.hub.docker.com/ubuntu:12.04
  ```
  (Downloads the image tagged `12.04` from the `ubuntu` repository on `registry.hub.docker.com`)

**Alternative Repositories:**
If the official Docker Hub is slow, you can download from alternative repositories by specifying the full server address:

```bash
$ sudo docker pull dl.dockerpool.com:5000/ubuntu:12.04
```

**Using the Downloaded Image:**
Once complete, you can immediately use the image, for example, to create a container running bash:

```bash
$ sudo docker run -t -i ubuntu:12.04 /bin/bash
root@fe7fc4bd8fc9:/#
```

## Listing Local Images

**Command:**
Use `docker images` to display all images on the local machine.

**Example Output:**
```bash
$ sudo docker images
REPOSITORY   TAG      IMAGE ID      CREATED       VIRTUAL SIZE
ubuntu       12.04    74fe38d11401  4 weeks ago   209.6 MB
ubuntu       precise  74fe38d11401  4 weeks ago   209.6 MB
ubuntu       14.04    99ec81b80c55  4 weeks ago   266 MB
ubuntu       latest   99ec81b80c55  4 weeks ago   266 MB
ubuntu       trusty   99ec81b80c55  4 weeks ago   266 MB
...
```

**Information Displayed:**

- REPOSITORY - Which repository the image comes from (e.g., ubuntu)
- TAG - Image tag/version (e.g., 14.04)
- IMAGE ID - Unique identifier for the image
- CREATED - Creation time
- VIRTUAL SIZE - Image size

**Key Points:**

- Image ID is unique: Notice that `ubuntu:14.04` and `ubuntu:trusty` share the same IMAGE ID, meaning they're actually the same image
- TAGs differentiate versions: Used to distinguish different images from the same repository (e.g., 10.04, 12.04, 14.04, etc.)

**Using Specific Tags:**
```bash
$ sudo docker run -t -i ubuntu:14.04 /bin/bash
```

**Default Behavior:**
If no TAG is specified, Docker defaults to using `latest`

## Creating Images

There are several methods to create images: download from Docker Hub and update, or create locally.

### Method 1: Modifying an Existing Image

Step 1: Start a container from a downloaded image
```bash
$ sudo docker run -t -i training/sinatra /bin/bash
root@0b2616b0e5a8:/#
```
*Note: Remember the container ID for later use*

Step 2: Make changes inside the container
```bash
root@0b2616b0e5a8:/# gem install json
```

Step 3: Exit and commit the changes
```bash
$ exit
$ sudo docker commit -m "Added json gem" -a "Docker Newbee" 0b2616b0e5a8 ouruser/sinatra:v2
4f177bd27a9ff0f6dc2a830403925b5360bfe0b93d476f7fc3231110e7f71b1c
```

**Parameters:**
- `-m`: Commit message (like version control)
- `-a`: Author information
- Container ID
- New image name and tag

Step 4: Verify the new image
```bash
$ sudo docker images
REPOSITORY        TAG     IMAGE ID      CREATED        VIRTUAL SIZE
training/sinatra  latest  5bc342fa0b91  10 hours ago   446.7 MB
ouruser/sinatra   v2      3c59e02ddd1a  10 hours ago   446.7 MB
```

Step 5: Use the new image
```bash
$ sudo docker run -t -i ouruser/sinatra:v2 /bin/bash
```

### Method 2: Building with Dockerfile

**Why Dockerfile?**
While `docker commit` is simple, it's not convenient for team sharing. `docker build` with Dockerfile is better.

Step 1: Create a Dockerfile
```bash
$ mkdir sinatra
$ cd sinatra
$ touch Dockerfile
```

Step 2: Write Dockerfile instructions
```dockerfile
# This is a comment
FROM ubuntu:14.04
MAINTAINER Docker Newbee
RUN apt-get -qq update
RUN apt-get -qqy install ruby ruby-dev
RUN gem install sinatra
```

**Key Point:** 
Each instruction in Dockerfile creates a new image layer.

## Dockerfile Syntax & Building Images

### Dockerfile Basic Syntax

- `#` - Comments
- `FROM` - Specifies the base image to use
- `MAINTAINER` - Maintainer information
- `RUN` - Executes commands during build (e.g., installing packages with apt-get)

### Building with docker build

**Command:**
```bash
$ sudo docker build -t="ouruser/sinatra:v2" .
```

**Parameters:**
- **`-t`**: Adds tag and specifies user information for the new image
- **`.`**: Path to Dockerfile (current directory), can specify exact Dockerfile path

**Build Process:**
```
Uploading context 2.56 kB
Step 0 : FROM ubuntu:14.04
Step 1 : MAINTAINER Kate Smith
Step 2 : RUN apt-get -qq update
Step 3 : RUN apt-get -qqy install ruby ruby-dev
Step 4 : RUN gem install sinatra
Successfully built 324104cde6ad
```

**How It Works:**
1. Uploads Dockerfile content first
2. Executes each instruction sequentially
3. Each step creates a new container, runs the instruction, and commits changes (like `docker commit`)
4. Returns final image ID when complete
5. All intermediate containers are removed and cleaned up

**Note:** An image cannot exceed 127 layers

### Additional Dockerfile Commands

```dockerfile
# Copy local files to image
ADD myApp /var/www

# Expose ports to external access
EXPOSE 80

# Command to run when container starts
CMD ["/usr/sbin/apachectl", "-D", "FOREGROUND"]
```

## Using the New Image

```bash
$ sudo docker run -t -i ouruser/sinatra:v2 /bin/bash
root@8196968dac35:/#
```

## Tagging Images

**Modify image tags with `docker tag`:**
```bash
$ sudo docker tag 5db5f8471261 ouruser/sinatra:devel

$ sudo docker images ouruser/sinatra
REPOSITORY       TAG     IMAGE ID      CREATED        VIRTUAL SIZE
ouruser/sinatra  latest  5db5f8471261  11 hours ago   446.7 MB
ouruser/sinatra  devel   5db5f8471261  11 hours ago   446.7 MB
ouruser/sinatra  v2      5db5f8471261  11 hours ago   446.7 MB
```

**Note**: Multiple tags can point to the same image ID

## Importing from Local File

You can import an image from a local file using OpenVZ (pioneer technology in container virtualization) templates.

**Example: Import Ubuntu 14.04**

Step 1: Import using `docker import`
```bash
$ sudo cat ubuntu-14.04-x86_64-minimal.tar.gz | docker import - ubuntu:14.04
```

Step 2: Verify the imported image
```bash
$ docker images
REPOSITORY   TAG    IMAGE ID      CREATED          VIRTUAL SIZE
ubuntu       14.04  05ac7c0b9383  17 seconds ago   215.5 MB
```

## Uploading Images

Users can share their created images by uploading them to repositories using `docker push`.

**Prerequisites:** Complete registration on Docker Hub

**Example: Push to Repository**
```bash
$ sudo docker push ouruser/sinatra
The push refers to a repository [ouruser/sinatra] (len: 1)
Sending image list
Pushing repository ouruser/sinatra (3 tags)
```

**Use Case:** 
After creating custom images, push them to Docker Hub or private repositories for sharing with others or reusing across different machines.

## Saving and Loading Images

### Saving Images

Use `docker save` to export an image to a local file.

**Example:**
```bash
$ sudo docker images
REPOSITORY   TAG    IMAGE ID      CREATED       VIRTUAL SIZE
ubuntu       14.04  c4ff7513909d  5 weeks ago   225.4 MB
...

$ sudo docker save -o ubuntu_14.04.tar ubuntu:14.04
```

### Loading Images

Use `docker load` to import an image from a local file back into the local image repository.

**Method 1:**
```bash
$ sudo docker load --input ubuntu_14.04.tar
```

**Method 2:**
```bash
$ sudo docker load < ubuntu_14.04.tar
```

This imports the image along with its related metadata (including tags).


## Removing Local Images

Use `docker rmi` to remove local images.

**Note:** `docker rm` removes containers, `docker rmi` removes images

**Example:**
```bash
$ sudo docker rmi training/sinatra
Untagged: training/sinatra:latest
Deleted: 5bc342fa0b91cabf65246837015197eecfa24b2213ed6a51a8974ae250fedd8d
Deleted: ed0fffdcdae5eb2c3a55549857a8be7fc8bc4241fb19ad714364cbfd7a56b22f
Deleted: 5c58979d73ae448df5af1d8142436d81116187a7633082650549c52c3a2418f0
```

**Note:** Before deleting an image, you must first use `docker rm` to delete all containers that depend on that image.

## How Docker Images Work

### Incremental Modifications and Maintenance

How does Docker implement incremental modifications and maintain images? Each image is composed of multiple layers. Docker uses Union FS (Union File System) to combine these different layers into a single image.

### Union FS Use Cases

**1. Disk Management:**
Mounting multiple disks to the same directory without using LVM or RAID

**2. Layered File System (Most Common):**
Combining a read-only branch with a writable branch

**Example - Live CD:**
Live CDs use this principle to allow users to perform write operations on top of an unchanged base image.

### Docker's Implementation

Docker containers built on AUFS (Advanced Multi-Layered Unification Filesystem) leverage the same principle:

- Base layers: Read-only (the image)
- Top layer: Writable (container modifications)
- All layers appear as a single unified filesystem

**Key Benefit:** This allows for:
- Efficient storage (shared base layers)
- Fast container creation
- Easy image versioning and updates
- Minimal disk space usage through layer reuse

---

# Docker Containers

**Definition**
A container is one or more applications running independently, along with their runtime environment.

**Comparison:**
- Virtual Machine: Simulates an entire operating system (providing runtime and system environment) plus applications running on top
- Container: Just the applications and their minimal runtime requirements


## Starting Containers

**Two Ways to Start Containers**

1. Create and start a new container from an image
2. Restart a stopped container

**Note:** 
Docker containers are so lightweight that users can delete and create them at any time.

## Create and Start New Container

**Command:** `docker run`

**Example 1: Simple command**
```bash
$ sudo docker run ubuntu:14.04 /bin/echo 'Hello world'
Hello world
```

**Example 2: Interactive bash terminal**
```bash
$ sudo docker run -t -i ubuntu:14.04 /bin/bash
root@af8bae53bdd3:/#
```

**Options:**
- `-t`: Allocates a pseudo-TTY and binds it to the container's standard input
- `-i`: Keeps the container's standard input open

**Interactive usage:**
```bash
root@af8bae53bdd3:/# pwd
/
root@af8bae53bdd3:/# ls
bin boot dev etc home lib lib64 media mnt opt proc root run sbin srv sys tmp usr var
```

## What Happens Behind the Scenes

When `docker run` creates a container, Docker performs these standard operations:

- Checks if the specified image exists locally; if not, downloads from public repository
- Creates and starts a container using the image
- Allocates a filesystem and mounts a writable layer on top of the read-only image layer
- Bridges a virtual port from the host's network bridge interface to the container
- Assigns an IP address from the address pool to the container
- Executes the user-specified application
- Container terminates after execution completes

**Starting a Stopped Container**

Use `docker start` to directly start a previously terminated container.

## Container Resource Efficiency

The container's core is the running application; only resources necessary for the application are included.

**Example: Check processes inside container**
```bash
root@ba267838cc1b:/# ps
PID TTY      TIME CMD
  1 ?    00:00:00 bash
 11 ?    00:00:00 ps
```

**Observation:** 
Only the specified bash application is running in the container.

**Result:** 
This characteristic makes Docker's resource utilization extremely high - it's genuinely lightweight virtualization.


## Running Containers in Daemon Mode

Often, you need Docker containers to run in the background in daemon mode. This is achieved by adding the `-d` parameter.

**Example: Run container in background**
```bash
$ sudo docker run -d ubuntu:14.04 /bin/sh -c "while true; do echo hello world; sleep 1; done"
1e5535038e285177d5214659a068137486f96ee5c2e85a4ac52dc83f2ebe4147
```

After starting, the container returns a unique ID.

**View container information:**
```bash
$ sudo docker ps
CONTAINER ID  IMAGE          COMMAND               CREATED        STATUS        PORTS  NAMES
1e5535038e28  ubuntu:14.04   /bin/sh -c 'while tr  2 minutes ago  Up 1 minute          insane_babbage
```

**Get container output:**
```bash
$ sudo docker logs insane_babbage
hello world
hello world
hello world
. . .
```

## Terminating Containers

**Stop a Running Container**

Use `docker stop` to terminate a running container.

**Automatic termination:** 
When the application specified in the Docker container terminates, the container automatically stops.

**Example:** 
For a container running only a terminal, when the user exits via `exit` command or `Ctrl+d`, the container immediately terminates.

**View Stopped Containers**

Use `docker ps -a` to see terminated containers:

```bash
$ sudo docker ps -a
CONTAINER ID  IMAGE                  COMMAND         CREATED          STATUS                        PORTS  NAMES
ba267838cc1b  ubuntu:14.04           "/bin/bash"     30 minutes ago   Exited (0) About a minute ago        trusting_newton
98e5efa7d997  training/webapp:latest "python app.py" About an hour ago Exited (0) 34 minutes ago            backstabbing_pike
```

**Restarting Containers**

- `docker start`: Restarts a stopped container
- `docker restart`: Terminates a running container and then restarts it


### Entering Containers

When using the `-d` parameter, containers run in the background. Sometimes you need to enter a container for operations. There are several methods:

### exec Command 

`docker exec` is Docker's built-in command.

**Example:**
```bash
$ sudo docker run -idt ubuntu
243c32535da7d142fb0e6df616a3c3ada0b8ab417937c853a9e1c251f499f550

$ sudo docker ps
CONTAINER ID  IMAGE          COMMAND      CREATED         STATUS         PORTS  NAMES
243c32535da7  ubuntu:latest  "/bin/bash"  18 seconds ago  Up 17 seconds         nostalgic_hypatia

$ sudo docker exec -ti nostalgic_hypatia bash
root@243c32535da7:/#
```

### attach Command

`docker attach` is also a Docker built-in command.

**Example:**
```bash
$ sudo docker run -idt ubuntu
243c32535da7d142fb0e6df616a3c3ada0b8ab417937c853a9e1c251f499f550

$ sudo docker attach nostalgic_hypatia
root@243c32535da7:/#
```

**How to exit without stopping:** 
Press `Ctrl+P` then `Ctrl+Q` to detach while keeping the container running.

**Drawbacks of attach:**
- Multiple windows attaching to the same container will synchronize displays
- If one window is blocked by a command, other windows cannot operate

### nsenter Command

**Installation:**
nsenter is included in util-linux version 2.23 and later.

**If not available, install from source:**
```bash
$ cd /tmp
$ curl https://www.kernel.org/pub/linux/utils/util-linux/v2.24/util-linux-2.24.tar.gz | tar -zxf-
$ cd util-linux-2.24
$ ./configure --without-ncurses
$ make nsenter && sudo cp nsenter /usr/local/bin
```

**Usage:**
nsenter can access another process's namespace. Requires root privileges.

**Steps:**

1. Find the container's first process PID:
```bash
$ PID=$(docker inspect --format "{{ .State.Pid }}" <container_name_or_id>)
```

2. Connect to the container:
```bash
$ nsenter --target $PID --mount --uts --ipc --net --pid
```

**Complete Example:**
```bash
$ sudo docker run -idt ubuntu
243c32535da7d142fb0e6df616a3c3ada0b8ab417937c853a9e1c251f499f550

$ sudo docker ps
CONTAINER ID  IMAGE          COMMAND      CREATED         STATUS         NAMES
243c32535da7  ubuntu:latest  "/bin/bash"  18 seconds ago  Up 17 seconds  nostalgic_hypatia

$ PID=$(docker-pid 243c32535da7)
10981

$ sudo nsenter --target 10981 --mount --uts --ipc --net --pid
root@243c32535da7:/#
```

**Simplified Approach: Helper Scripts**

Download and install helper functions:
```bash
$ wget -P ~ https://github.com/yeasy/docker_practice/raw/master/_local/.bashrc_docker
$ echo "[ -f ~/.bashrc_docker ] && . ~/.bashrc_docker" >> ~/.bashrc
$ source ~/.bashrc
```

**Convenient commands defined:**
- `docker-pid`: Get a container's PID
- `docker-enter`: Enter a container or execute commands directly inside

**Usage:**
```bash
$ echo $(docker-pid <container_name>)
$ docker-enter <container_name> ls
```


## Exporting and Importing Containers

**Exporting Containers**

Use `docker export` to export a local container.

**Example:**
```bash
$ sudo docker ps -a
CONTAINER ID  IMAGE          COMMAND      CREATED      STATUS                   PORTS  NAMES
7691a814370e  ubuntu:14.04   "/bin/bash"  36 hours ago Exited (0) 21 hours ago         test

$ sudo docker export 7691a814370e > ubuntu.tar
```

This exports the container snapshot to a local file.

**Importing Container Snapshots**

Use `docker import` to import a container snapshot file as an image.

**Example 1: Import from file**
```bash
$ cat ubuntu.tar | sudo docker import - test/ubuntu:v1.0

$ sudo docker images
REPOSITORY    TAG   IMAGE ID      CREATED              VIRTUAL SIZE
test/ubuntu   v1.0  9d37a6082e97  About a minute ago   171.3 MB
```

**Example 2: Import from URL or directory**
```bash
$ sudo docker import http://example.com/exampleimage.tgz example/imagerepo
```

**Key Difference: docker load vs docker import**

`docker load`:
- Preserves complete history and metadata
- Larger file size
- Cannot respecify tags/metadata

`docker import`:
- Discards all history and original metadata
- Only saves the current snapshot state
- Smaller file size
- Can respecify tags and metadata during import


## Deleting Containers

Use `docker rm` to delete a stopped container.

**Example:**
```bash
$ sudo docker rm trusting_newton
trusting_newton
```

**Delete a running container:**
Add the `-f` parameter. Docker will send a SIGKILL signal to the container.

```bash
$ sudo docker rm -f <container_name_or_id>
```

---

# Docker Repository

**Definition**

A repository is a centralized location for storing images.

**Common confusion: Repository vs Registry Server**
- Registry Server: The actual server managing repositories
- Each server can host multiple repositories
- Each repository contains multiple images

**Example:** 
For `dl.dockerpool.com/ubuntu`:
- `dl.dockerpool.com` = Registry server address
- `ubuntu` = Repository name

**Note:** 
In most cases, strictly distinguishing between these two concepts isn't necessary.


## Docker Hub

Docker's official public repository containing over 15,000 images. Most needs can be met by downloading images directly from Docker Hub.

### Login

Register and login using `docker login`command (enter username, password, and email).

Upon successful registration, authentication information is saved in `.dockercfg` in the local user directory.

## Basic Operations

### Searching Images

Use `docker search` without login to search official repositories.

**Example: Search for CentOS**
```bash
$ sudo docker search centos
NAME                      DESCRIPTION                           STARS  OFFICIAL  AUTOMATED
centos                    The official build of CentOS.         465    [OK]
tianon/centos             CentOS 5 and 6, created using rinse   28
blalor/centos             Bare-bones base CentOS 6.5 image      6      [OK]
saltstack/centos-6-minimal                                      6      [OK]
tutum/centos-6.4          DEPRECATED. Use tutum/centos:6.4...   5      [OK]
...
```

**Information displayed:**
- Image name
- Description
- Stars (popularity rating)
- Official build indicator
- Automated build indicator

### Image Types

1. Base/Root Images (e.g., `centos`)
- Created, validated, and supported by Docker
- Use single-word names
- Official images

2. User Images (e.g., `tianon/centos`)
- Created and maintained by Docker users
- Include username prefix (`user_name/`)

**Filter by stars:** 
Use `-s N` parameter to show only images with N or more stars

### Downloading Images

**Example: Download official CentOS**
```bash
$ sudo docker pull centos
Pulling repository centos
0b443ba03958: Download complete
539c0211cd76: Download complete
511136ea3c5a: Download complete
7064731afe90: Download complete
```

### Pushing Images

After login, use `docker push` to push images to Docker Hub.


### Automated Builds

**Purpose:** 
Extremely convenient for images requiring frequent program updates.

**Problem it solves:** 
Manually updating images when software releases new versions is tedious.

**Solution:** 
Automated Builds allow Docker Hub to track a target website (currently supports GitHub or BitBucket). When new commits occur, builds execute automatically.

### Setup Steps

1. Create and login to Docker Hub and target website
2. Connect target website account to Docker Hub
3. Configure an automated build in Docker Hub
4. Select a project (must contain Dockerfile) and branch from target website
5. Specify Dockerfile location and submit build

**Monitoring:** 
Track build status on Docker Hub's Automated Builds page after setup.


## Private Repository

Sometimes using public repositories like Docker Hub isn't convenient. Users can create a local repository for private use.

**docker-registry**

Official tool for creating private image repositories.


### Installation and Running

#### Method 1: Running docker-registry as a Container

**Basic setup:**
```bash
$ sudo docker run -d -p 5000:5000 registry
```

This starts a local private repository using the official registry image.

**Advanced: Configure with Amazon S3 storage**
```bash
$ sudo docker run \
  -e SETTINGS_FLAVOR=s3 \
  -e AWS_BUCKET=acme-docker \
  -e STORAGE_PATH=/registry \
  -e AWS_KEY=AKIAHSHB43HS3J92MXZ \
  -e AWS_SECRET=xdDowwlK7TJajV1Y7EoOZrmuPEJlHYcNP2k4j49T \
  -e SEARCH_BACKEND=sqlalchemy \
  -p 5000:5000 \
  registry
```

**Use local configuration file:**
```bash
$ sudo docker run -d -p 5000:5000 \
  -v /home/user/registry-conf:/registry-conf \
  -e DOCKER_REGISTRY_CONFIG=/registry-conf/config.yml \
  registry
```

**Store images on local path:**
By default, repositories are created in `/tmp/registry` inside the container. Use `-v` parameter to store images locally.

```bash
$ sudo docker run -d -p 5000:5000 \
  -v /opt/data/registry:/tmp/registry \
  registry
```

#### Method 2: Local Installation

**Ubuntu:**
```bash
$ sudo apt-get install -y build-essential python-dev libevent-dev python-pip liblzma-dev swig
$ sudo pip install docker-registry
```

**CentOS:**
```bash
$ sudo yum install -y python-devel libevent-devel python-pip gcc xz-devel
$ sudo python-pip install docker-registry
```

**Install from source:**
```bash
$ sudo apt-get install build-essential python-dev libevent-dev python-pip libssl-dev liblzma-dev libffi-dev
$ git clone https://github.com/docker/docker-registry.git
$ cd docker-registry
$ sudo python setup.py install
```

**Configure:**
```bash
$ cp config/config_sample.yml config/config.yml
```
Modify `storage_path` in the `dev` template section to point to your local storage path.

**Start web service:**
```bash
$ sudo gunicorn -c contrib/gunicorn.py docker_registry.wsgi:application
```

Or:
```bash
$ sudo gunicorn --access-logfile - --error-logfile - -k gevent -b 0.0.0.0:5000 -w 4 --max-requests 100 docker_registry.wsgi:application
```

Access `localhost:5000` - if you see docker-registry version info, it's running successfully.


## Using Private Repository

### Upload, Download, and Search Images

**Example private repository:** `192.168.7.26:5000`

**Step 1: View local images**
```bash
$ sudo docker images
REPOSITORY  TAG     IMAGE ID      CREATED      VIRTUAL SIZE
ubuntu      latest  ba5877dc9bec  6 weeks ago  192.7 MB
ubuntu      14.04   ba5877dc9bec  6 weeks ago  192.7 MB
```

**Step 2: Tag the image**
Format: `docker tag IMAGE[:TAG] [REGISTRYHOST/][USERNAME/]NAME[:TAG]`

```bash
$ sudo docker tag ba58 192.168.7.26:5000/test

$ docker images
REPOSITORY              TAG     IMAGE ID      CREATED      VIRTUAL SIZE
ubuntu                  14.04   ba5877dc9bec  6 weeks ago  192.7 MB
ubuntu                  latest  ba5877dc9bec  6 weeks ago  192.7 MB
192.168.7.26:5000/test  latest  ba5877dc9bec  6 weeks ago  192.7 MB
```

**Step 3: Push to private repository**
```bash
$ sudo docker push 192.168.7.26:5000/test
The push refers to a repository [192.168.7.26:5000/test] (len: 1)
Sending image list
Pushing repository 192.168.7.26:5000/test (1 tags)
...
Pushing tag for rev [ba5877dc9bec] on {http://192.168.7.26:5000/v1/repositories/test/tags/latest}
```

**Step 4: Verify upload with curl**
```bash
$ curl http://192.168.7.26:5000/v1/search
{"num_results": 7, "query": "", "results": [...{"description": "", "name": "library/test"}]}
```

The presence of `"library/test"` confirms successful upload.

**Step 5: Pull from another machine**
```bash
$ sudo docker pull 192.168.7.26:5000/test
Pulling repository 192.168.7.26:5000/test
ba5877dc9bec: Download complete
...

$ sudo docker images
REPOSITORY              TAG     IMAGE ID      CREATED      VIRTUAL SIZE
192.168.7.26:5000/test  latest  ba5877dc9bec  6 weeks ago  192.7 MB
```

### Batch Upload Script

Use this script to batch upload local images to the registry server (defaults to `127.0.0.1:5000`):

```bash
$ wget https://github.com/yeasy/docker_practice/raw/master/_local/push_images.sh
$ sudo chmod a+x push_images.sh
$ ./push_images.sh ubuntu:latest centos:centos7
```

The script will upload specified images to your private registry automatically.


## Repository Configuration File

Docker's Registry uses configuration files to provide repository modules (flavors) that users can directly use for development or production deployment.


### Available Flavors

In the `config_sample.yml` file, you'll find these pre-configured flavors:

- common: Basic configuration
- local: Store data to local filesystem
- s3: Store data to AWS S3
- dev: Basic configuration using local module
- test: Used for unit testing
- prod: Production environment configuration (similar to s3)
- gcs: Store data to Google Cloud Storage
- swift: Store data to OpenStack Swift service
- glance: Store data to OpenStack Glance service with local filesystem as backup
- glance-swift: Store data to OpenStack Glance service with Swift as backup
- elliptics: Store data to Elliptics key/value storage

**Custom flavors**: 
Users can add their own custom template sections.


### Using Flavors

**Default flavor:** `dev`

**Set a different default flavor:**
```bash
export SETTINGS_FLAVOR=dev
```

**Environment Variables**

Configuration files support loading values from environment variables.

**Syntax:** `_env:VARIABLENAME[:DEFAULT]`


**Example Configuration**

```yaml
common:
  loglevel: info
  search_backend: "_env:SEARCH_BACKEND:"
  sqlalchemy_index_database: "_env:SQLALCHEMY_INDEX_DATABASE:sqlite:////tmp/docker-registry.db"

prod:
  loglevel: warn
  storage: s3
  s3_access_key: _env:AWS_S3_ACCESS_KEY
  s3_secret_key: _env:AWS_S3_SECRET_KEY
  s3_bucket: _env:AWS_S3_BUCKET
  boto_bucket: _env:AWS_S3_BUCKET
  storage_path: /srv/docker
  smtp_host: localhost
  from_addr: docker@myself.com
  to_addr: my@myself.com

dev:
  loglevel: debug
  storage: local
  storage_path: /home/myself/docker

test:
  storage: local
  storage_path: /tmp/tmpdockertmp
```

**Key points:**
- common: Shared base settings
- prod: Production with S3 storage and email notifications
- dev: Development with local storage and debug logging
- test: Testing with temporary local storage

---

# Docker Data Management

There are two main methods to manage data inside Docker and between containers.

## Data Volumes
A data volume is a special directory that bypasses the Union File System (UFS) and can be shared among multiple containers.

**Key features:**
- Shared and reusable between containers
- Changes take effect immediately
- Image updates don’t affect the volume
- Persists until no containers use it

**Creating a volume:** 
Use the `-v` option when running a container. 

**Example:**
```bash
$ docker run -d -P --name web -v /webapp training/webapp python app.py
```

You can also define volumes in a Dockerfile with the `VOLUME` instruction.

**Mounting a host directory or file:**

   You can mount a local directory or file using the `-v` flag.
   ```bash
   $ docker run -d -P --name web -v /src/webapp:/opt/webapp training/webapp python app.py
   ```

The host path must be absolute; Docker will create it if missing.
- Add `:ro` to make it read-only.
- Example for mounting a single file:
   ```bash
   $ docker run --rm -it -v ~/.bash_history:/.bash_history ubuntu /bin/bash
   ```
- Note: 
Avoid mounting single files with editors like `vi` or `sed --inplace` as inode changes can cause errors.

## Data Volume Containers

A data volume container is a dedicated container used solely to share data volumes with others.

**Example:**
   ```bash
   $ docker run -d -v /dbdata --name dbdata training/postgres echo "Data-only container"
   $ docker run -d --volumes-from dbdata --name db1 training/postgres
   $ docker run -d --volumes-from dbdata --name db2 training/postgres
   ```

You can mount volumes from multiple containers using several `--volumes-from` flags.Even if the source container stops, the volume remains until all containers using it are removed. To delete a volume, remove the last container with `docker rm -v`.

## Backup & Restore

**Backup:**

   ```bash
   $ docker run --volumes-from dbdata -v $(pwd):/backup ubuntu tar cvf /backup/backup.tar /dbdata
   ```
**Restore:**

   ```bash
   $ docker run -v /dbdata --name dbdata2 ubuntu /bin/bash
   $ docker run --volumes-from dbdata2 -v $(pwd):/backup busybox tar xvf /backup/backup.tar
   ```

**In summary:**
Docker data can be managed via *data volumes* (for persistence and sharing) or *data volume containers* (for structured sharing between containers). Volumes simplify data reuse, isolation, and portability, supporting easy backup and migration across containers.

---

# Docker Networking

Docker provides flexible networking features that allow containers to be accessed externally or to communicate with each other.

## External Access to Containers

You can make containerized network applications accessible from outside using port mapping with the `-P` or `-p` options.

**`-P`: Automatic Port Mapping**

Randomly maps a host port (in the range 49000–49900) to an exposed container port.

**Example:**

```bash
$ docker run -d -P training/webapp python app.py
$ docker ps -l
```

**Output example:**

```
0.0.0.0:49155->5000/tcp
```

The web app inside the container can now be accessed via host port 49155.

You can check logs with:

```bash
$ docker logs -f nostalgic_morse
```

**`-p`: Manual Port Mapping**

Allows explicit port and IP binding. Only one container can bind to a given host port.

**Supported formats:**

```
ip:hostPort:containerPort
ip::containerPort
hostPort:containerPort
```

### Common Port Mapping Scenarios

**Map All Host IPs**

```bash
$ docker run -d -p 5000:5000 training/webapp python app.py
```

Maps all network interfaces on the host’s port 5000 to the container’s port 5000.

**Bind to a Specific IP Address**

```bash
$ docker run -d -p 127.0.0.1:5000:5000 training/webapp python app.py
```

Binds the container’s port 5000 only to localhost (127.0.0.1).

**Assign a Random Host Port for a Specific IP**

```bash
$ docker run -d -p 127.0.0.1::5000 training/webapp python app.py
```

Docker will auto-assign a random host port.

**Expose UDP Ports**

```bash
$ docker run -d -p 127.0.0.1:5000:5000/udp training/webapp python app.py
```

### Viewing Port Configurations

Use the following command to check which host ports are mapped to container ports:

```bash
$ docker port nostalgic_morse 5000
```

Example output:

```
127.0.0.1:49155
```

### Additional Notes

Each container has its own internal network and IP address (viewable via `docker inspect`).
You can specify multiple ports using multiple `-p` flags:

```bash
$ docker run -d -p 5000:5000 -p 3000:80 training/webapp python app.py
```

**Summary:**
Docker networking enables flexible exposure of container services to the host and external networks through configurable port mapping. You can automatically or manually assign ports, bind to specific IPs, support both TCP and UDP, and manage multiple mappings per container.


## Docker Container Linking

Docker’s container linking system provides a way for containers to communicate securely without exposing ports to the outside world. It establishes an internal connection (tunnel) between a source container and a receiving container, allowing the latter to access specific information about the former.


### Custom Container Naming

Links rely on container names, so assigning meaningful names is recommended.

Use `--name` to set a custom name when creating a container:

```bash
$ docker run -d -P --name web training/webapp python app.py
```
You can verify the name with:

```bash
$ docker ps -l
$ docker inspect -f "{{ .Name }}" <container_id>
```

Container names must be unique. To reuse a name, first remove the old container:

```bash
$ docker rm web
```

The `--rm` flag automatically deletes a container when it exits (cannot be used with `-d`).


### Creating Linked Containers

Use the `--link` flag to securely connect containers.

**Example setup:**

1. Create a database container:

   ```bash
   $ docker run -d --name db training/postgres
   ```

2. Remove any previous `web` container:

   ```bash
   $ docker rm -f web
   ```
3. Create a **web container** linked to the `db` container:

   ```bash
   $ docker run -d -P --name web --link db:db training/webapp python app.py
   ```
Here, `--link db:db` means linking to the container named db and assigning it the alias db inside the web container.

You can check active links with:
```bash
$ docker ps
```

Output shows both containers:

```
db , web/db
```

This indicates that the `web` container is linked to `db`.


### How Linking Works

Docker creates a secure internal tunnel between linked containers — no need to expose ports externally. The `db` container does not need `-p` or `-P` flags. Information about linked containers is shared in two ways:
1. Environment Variables
2. Updated `/etc/hosts` file

### Environment Variables

When a container is linked, Docker automatically injects environment variables containing the linked container’s connection details.
Example:

```bash
docker run --rm --name web2 --link db:db training/webapp env
```

Relevant environment variables:

```
DB_NAME=/web2/db
DB_PORT=tcp://172.17.0.5:5432
DB_PORT_5000_TCP_ADDR=172.17.0.5
DB_PORT_5000_TCP_PORT=5432
```

These variables help the web container connect to the database using the alias `DB`.


### /etc/hosts File Updates

Docker also modifies the `/etc/hosts` file inside the receiving container:

```bash
docker run -it --rm --link db:db training/webapp /bin/bash
cat /etc/hosts
```

Example entries:

```
172.17.0.7 aed84ee21bde
172.17.0.5 db
```

This allows the `web` container to resolve the `db` hostname directly to its internal IP.

You can test the connection:

```bash
apt-get install -yqq inetutils-ping
ping db
```

The command should resolve `db` to `172.17.0.5`.


### Linking Multiple Containers

You can link multiple child containers (e.g., several web containers) to a single parent container (e.g., one database), enabling scalable multi-container architectures.

---

# Docker Advanced Networking

This section explains Docker’s advanced networking concepts and configurations. 

When Docker starts, it automatically creates a virtual bridge on the host called `docker0` — essentially a Linux software switch that connects network interfaces and forwards packets between them.

## Docker Bridge

* `docker0` is a virtual network bridge that allows communication between containers and the host.
* Docker assigns `docker0` an IP address from a private subnet defined in RFC1918, typically:

  ```
  172.17.42.1/16 (subnet mask 255.255.0.0)
  ```

* All containers created afterward receive IP addresses within this same subnet (e.g., `172.17.x.x`).

## Virtual Ethernet Pairs

For every container, Docker creates a veth pair — two linked virtual network interfaces.

  * One end (`eth0`) resides inside the container.
  * The other end (e.g., `vethAQI2QT`) stays on the host and is attached to the `docker0` bridge.
* When a data packet is sent through one end, the other end automatically receives it.

## Network Communication

This design allows:
  * The host to communicate directly with containers.
  * Containers to communicate with each other via the `docker0` bridge.

In essence, Docker creates a virtual shared network connecting the host and all containers seamlessly.


![Side-by-side architectural diagram comparing virtualization approaches. Left side shows traditional VM architecture with multiple full Guest OS stacks and isolated bins/libs for each application. Right side demonstrates Docker container architecture where multiple applications share a single host OS and Docker Engine layer, demonstrating improved resource efficiency and reduced overhead](./Container_On_Docker.png "Comparative architecture diagram illustrating efficiency gains of Docker containers versus traditional VMs")


### Network Basics

* When Docker starts, it creates a virtual bridge called **`docker0`**, which acts as a software switch connecting containers and the host.
* `docker0` is automatically assigned a private IP subnet (e.g., `172.17.0.0/16`), and each container gets an IP address from this range.
* Each container has a veth pair (virtual Ethernet interface), linking the container’s `eth0` with a host-side interface (e.g., `vethXYZ`), enabling communication between host and containers.


### Network Configuration Options

**Docker Daemon Options**

These options are set when starting the Docker service:

* `-b` / `--bridge`: specify which bridge to use.
* `--bip`: customize the IP subnet and mask for `docker0`.
* `--icc`: allow or deny inter-container communication.
* `--ip-forward`: enable packet forwarding.
* `--iptables`: control whether Docker modifies iptables rules.
* `--mtu`: set MTU for container networking.
* `--dns` / `--dns-search`: set default DNS and search domain.

**Container-Specific Options**

These are set during `docker run`:

* `-h` / `--hostname`: set container hostname.
* `--link`: link containers together and create host entries.
* `--net`: define network mode (`bridge`, `none`, `container`, `host`).
* `-p` / `-P`: expose or map container ports to the host.


## DNS Settings

* Docker mounts `/etc/hostname`, `/etc/hosts`, and `/etc/resolv.conf` inside each container.
* This allows DNS updates on the host to automatically reflect inside containers.
* You can override defaults using:

  * `--hostname`: sets container hostname.
  * `--link`: adds linked container names to `/etc/hosts`.
  * `--dns`: specify DNS server.
  * `--dns-search`: define DNS search domain.


## Access Control

**External Network Access**

* Containers need IP forwarding enabled to reach external networks:

  ```bash
  $ sysctl -w net.ipv4.ip_forward=1
  ```
* Docker automatically enables this if started with `--ip-forward=true`.

**Inter-Container Access**

* Requires both:

  1. Containers connected to the same bridge (`docker0` by default).
  2. Firewall (iptables) rules allowing communication.

* By default, containers can communicate (`--icc=true`).
  To restrict, set `--icc=false` or modify `/etc/default/docker`:

  ```
  $ DOCKER_OPTS=--icc=false
  ```

**Using iptables**

* Docker modifies `iptables` to manage traffic between containers.
* With `--icc=false`, communication is blocked unless explicitly linked using:

  ```
  $ --link=CONTAINER_NAME:ALIAS
  ```
* This automatically adds specific `ACCEPT` rules in `iptables` allowing the linked containers to communicate through exposed ports.


## Port Mapping Implementation in Docker

By default, containers can access external networks, but external networks cannot access containers directly.

### Outbound Access

All outgoing connections from containers are NAT-translated (Network Address Translation) using iptables source address masquerading. Docker automatically sets this rule in the `nat` table:

  ```bash
  $ sudo iptables -t nat -nL
  Chain POSTROUTING (policy ACCEPT)
  target     prot opt source          destination
  MASQUERADE all  -- 172.17.0.0/16   !172.17.0.0/16
  ```

This rule masks container IPs (`172.17.0.0/16`) as the host system’s IP when accessing external networks. The MASQUERADE target is dynamic—it automatically adapts to the host’s current IP address (unlike static `SNAT`).


### Inbound Access

To allow external access to a container, you must map ports using the `-p` or `-P` flag in `docker run`.

**Example 1: Automatic Mapping (`-P`)**

Docker randomly maps exposed container ports to available host ports:

```bash
$ docker run -d -P nginx
```

Resulting iptables rule:

```bash
Chain DOCKER (2 references)
target  prot opt source destination
DNAT    tcp  --  0.0.0.0/0  0.0.0.0/0  tcp dpt:49153 to:172.17.0.2:80
```

→ The host port 49153 forwards to container port 80.

**Example 2: Manual Mapping (`-p`)**

You can specify host–container port pairs:

```bash
$ docker run -d -p 80:80 nginx
```

Resulting rule:

```bash
Chain DOCKER (2 references)
target  prot opt source destination
DNAT    tcp  --  0.0.0.0/0  0.0.0.0/0  tcp dpt:80 to:172.17.0.2:80
```


### Restricting Access

By default, port mappings apply to all host interfaces (`0.0.0.0`). You can restrict access by specifying the host IP:

  ```bash
  -p 192.168.1.100:8080:80
  -p 127.0.0.1::80
  ```

→ Only connections to the specified IP/interface will be accepted.


### Binding a Fixed Host IP

To make Docker always bind to a fixed IP, set the following in `/etc/default/docker`:

  ```bash
  DOCKER_OPTS="--ip=IP_ADDRESS"
  ```

Then restart Docker for the change to take effect.


## Docker Bridge Network Configuration

**Default Bridge: `docker0`**

* When Docker starts, it automatically creates a virtual bridge called `docker0`.
* This bridge connects all containers and the host into the same local network.
* It is based on the Linux bridge mechanism (software switch).
* Docker assigns:

  * An IP address and subnet mask (e.g., `172.17.42.1/16`)
  * An MTU (Maximum Transmission Unit) — usually 1500 bytes
* These parameters can be customized at startup:

  ```bash
  --bip=CIDR   # Example: --bip=192.168.1.5/24
  --mtu=BYTES  # Example: --mtu=1400
  ```


**Viewing the Bridge**

Use the `brctl` command (install via `sudo apt-get install bridge-utils`) to inspect the bridge and its interfaces:

```bash
$ sudo brctl show
bridge name  bridge id        STP enabled  interfaces
docker0      8000.3a1d7362b4ee  no          veth65f9
```


**Container IP Assignment**

Each new container gets an IP address from the subnet managed by `docker0` (e.g., `172.17.0.x`). The default gateway for containers is the host’s `docker0` interface.

Example inside a container:

```bash
$ ip addr show eth0
inet 172.17.0.3/16 scope global eth0

$ ip route
default via 172.17.42.1 dev eth0
```

**Custom Bridge Configuration**

You can replace `docker0` with your own bridge.

**Steps:**

1. Stop the Docker service

   ```bash
   sudo service docker stop
   ```

2. Remove the default bridge

   ```bash
   sudo ip link set dev docker0 down
   sudo brctl delbr docker0
   ```

3. Create a new bridge

   ```bash
   sudo brctl addbr bridge0
   sudo ip addr add 192.168.5.1/24 dev bridge0
   sudo ip link set dev bridge0 up
   ```

4. Verify

   ```bash
   ip addr show bridge0
   ```

   Output example:

   ```
   4: bridge0: <BROADCAST,MULTICAST,UP> ...
   inet 192.168.5.1/24 scope global bridge0
   ```

5. Tell Docker to use the new bridge
   Add the following to `/etc/default/docker`:

   ```bash
   $ echo DOCKER_OPTS="-b=bridge0"
   ```

6. Restart Docker

   ```bash
   sudo service docker start
   ```


**Result**

* New containers are now connected to `bridge0` instead of `docker0`.
* You can verify connections with:

  ```bash
  sudo brctl show
  ```
* Inside containers, use:

  ```bash
  ip addr
  ip route
  ```

  to check IP and routing configurations.


## Editing Network Configuration Files in Containers

Starting from Docker 1.2.0, you can manually edit the following files inside a running container:

* `/etc/hosts`
* `/etc/hostname`
* `/etc/resolv.conf`

However, these edits are temporary, they last only for the current container session. The changes are not saved after stopping, restarting, or committing (`docker commit`) the container.

---

# Docker Advanced Use Cases

## Create a P2P Connection

By default, all Docker containers are connected through the virtual subnet managed by `docker0`. Sometimes, users may want direct communication between two containers without passing through the bridge. This can be achieved by creating a pair of virtual Ethernet (veth) interfaces, one in each container, forming a point-to-point link.

**Step-by-Step Procedure**

1. Start two containers with no default network

   ```bash
   $ sudo docker run -it --rm --net=none base /bin/bash
   root@1f1f4c1f931a:/#

   $ sudo docker run -it --rm --net=none base /bin/bash
   root@12e343489d2f:/#
   ```

2. Find their process IDs (PIDs)

   ```bash
   $ sudo docker inspect -f '{{.State.Pid}}' 1f1f4c1f931a
   2989
   $ sudo docker inspect -f '{{.State.Pid}}' 12e343489d2f
   3004
   ```

3. Create network namespace links

   ```bash
   $ sudo mkdir -p /var/run/netns
   $ sudo ln -s /proc/2989/ns/net /var/run/netns/2989
   $ sudo ln -s /proc/3004/ns/net /var/run/netns/3004
   ```

4. Create a pair of virtual Ethernet interfaces

   ```bash
   $ sudo ip link add A type veth peer name B
   ```

5. Assign interface A to the first container

   ```bash
   $ sudo ip link set A netns 2989
   $ sudo ip netns exec 2989 ip addr add 10.1.1.1/32 dev A
   $ sudo ip netns exec 2989 ip link set A up
   $ sudo ip netns exec 2989 ip route add 10.1.1.2/32 dev A
   ```

6. Assign interface B to the second container

   ```bash
   $ sudo ip link set B netns 3004
   $ sudo ip netns exec 3004 ip addr add 10.1.1.2/32 dev B
   $ sudo ip netns exec 3004 ip link set B up
   $ sudo ip netns exec 3004 ip route add 10.1.1.1/32 dev B
   ```

Now the two containers can ping each other directly via the P2P link — no subnet or bridge is needed.


**Notes**

* This point-to-point setup can also be done without `--net=none`, allowing the containers to still use the original Docker network.
* A similar approach can create a container that communicates only with the host.
* However, in most cases, using:

  ```bash
  --icc=false
  ```

to disable inter-container communication is a simpler and more secure approach.


## Using Supervisor to Manage Programs

When a Docker container starts, it usually runs a single program such as an SSH or Apache daemon. However, sometimes we need to run multiple services on the same container. This can be done by either adding multiple startup commands to a script or by using a process management tool.

In this section, we’ll use Supervisor to manage multiple programs inside a container. Supervisor allows better control, monitoring, and restarting of running processes. Here we’ll demonstrate running both SSH and Apache services simultaneously.


### Configuration

First, create a Dockerfile as follows:

```dockerfile
FROM ubuntu:13.04
MAINTAINER examples@docker.com
RUN echo "deb http://archive.ubuntu.com/ubuntu precise main universe" > /etc/apt/sources.list
RUN apt-get update && apt-get upgrade -y
RUN apt-get install -y openssh-server apache2 supervisor
RUN mkdir -p /var/run/sshd /var/log/supervisor
COPY supervisord.conf /etc/supervisor/conf.d/supervisord.conf
EXPOSE 22 80
CMD ["/usr/bin/supervisord"]
```

This installs SSH, Apache, and Supervisor, creates necessary directories, copies the Supervisor configuration file, and exposes ports 22 (SSH) and 80 (HTTP). The container starts using `supervisord`.


### Supervisor Configuration

`/etc/supervisor/conf.d/supervisord.conf`:

```
[supervisord]
nodaemon=true

[program:sshd]
command=/usr/sbin/sshd -D

[program:apache2]
command=/bin/bash -c "source /etc/apache2/envvars && exec /usr/sbin/apache2 -DFOREGROUND"
```

* The `[supervisord]` section runs Supervisor in the foreground.
* The `[program:sshd]` and `[program:apache2]` sections define how to start each service.


### Usage

Build the image:

```bash
$ sudo docker build -t test/supervisord .
```

Run the container:

```bash
$ sudo docker run -p 22 -p 80 -t -i test/supervisord
```

You’ll see logs showing Supervisor starting and launching both `sshd` and `apache2`.
By mapping multiple ports with `-p`, you can access both SSH and Apache from the host.

This approach can also be used to create a base image with only SSH, which other images can build upon.


## Building a Tomcat / WebLogic Cluster


### Installing the Tomcat Image

Prepare the required JDK and Tomcat installation files under your home directory, then start a container:

```bash
$ docker run -t -i -v /home:/opt/data --name mk_tomcat ubuntu /bin/bash
```

This command mounts the local `/home` directory to `/opt/data` in the container (it will be created automatically if missing).

After setting up the JDK environment variables, place the Tomcat files under `/opt/apache-tomcat`.

Edit `/etc/supervisor/conf.d/supervisord.conf` to add Tomcat:

```
[supervisord]
nodaemon=true

[program:tomcat]
command=/opt/apache-tomcat/bin/startup.sh

[program:sshd]
command=/usr/sbin/sshd -D
```

Then commit the container as a new image:

```bash
docker commit ac6474aeb31d tomcat
```

Create a new `Dockerfile`:

```dockerfile
FROM mk_tomcat
EXPOSE 22 8080
CMD ["/usr/bin/supervisord"]
```

Build the Tomcat image:

```bash
docker build -t tomcat tomcat
```


### Installing the WebLogic Image

The setup process is similar to Tomcat. Example configuration files:

**supervisord.conf**

```
[supervisord]
nodaemon=true

[program:weblogic]
command=/opt/Middleware/user_projects/domains/base_domain/bin/startWebLogic.sh

[program:sshd]
command=/usr/sbin/sshd -D
```

**Dockerfile**

```dockerfile
FROM weblogic
EXPOSE 22 7001
CMD ["/usr/bin/supervisord"]
```


### Using the Tomcat / WebLogic Images

**Volume Mounting**

When starting containers, use the `-v` parameter:

```bash
-v /host:/container
```

This mounts a local directory to the container so that updates made on the host are instantly reflected inside the container — useful for updating code or configuration.


### Setting Up the Tomcat Cluster

Simply start multiple Tomcat containers:

```bash
$ docker run -d -p 204:22 -p 7003:8080 -v /home/data:/opt/data --name tm1 tomcat /usr/bin/supervisord
% docker run -d -p 205:22 -p 7004:8080 -v /home/data:/opt/data --name tm2 tomcat /usr/bin/supervisord
$ docker run -d -p 206:22 -p 7005:8080 -v /home/data:/opt/data --name tm3 tomcat /usr/bin/supervisord
```

Each container runs Tomcat on a different port, forming a simple cluster.


### Setting Up the WebLogic Cluster

WebLogic uses the concept of a domain. You can deploy in two ways:

**1: Administrator + Node Servers**

In `supervisord`, define both the administrator server and node startup scripts.

Pros:

* Supports WebLogic clustering and synchronization.
* Deploying an app once distributes it across the cluster.

Cons:

* More complex Docker setup.
* Not easily scalable — adding new nodes requires manual configuration on the administrator server and updating container startup scripts.

**2: All Programs on Admin Server**

Install everything on the admin server image, and start multiple containers when scaling.

Pros:

* Simple setup, easy scaling.
* Recommended for development and testing environments.

Example:

```bash
$ docker run -d -p 204:22 -p 7001:7001 -v /home/data:/opt/data --name node1 weblogic /usr/bin/supervisord
$ docker run -d -p 205:22 -p 7002:7001 -v /home/data:/opt/data --name node2 weblogic /usr/bin/supervisord
$ docker run -d -p 206:22 -p 7003:7001 -v /home/data:/opt/data --name node3 weblogic /usr/bin/supervisord
```

Finally, configure Nginx at the front end for load balancing across the cluster.


## Connecting Containers Across Multiple Physical Hosts (Exposing Containers to a Real Network)

By default, Docker uses a bridge network called `docker0`. This bridge connects all container interfaces only within the same host. For example, on the host, you can see how container virtual network interfaces (typically named `veth*`) are connected through the `docker0` bridge:

```bash
[root@opnvz ~]# brctl show
bridge name bridge id           STP enabled interfaces
docker0     8000.56847afe9799   no          veth0889
```

Inside a container, the network address usually looks like this:

```bash
root@ac6474aeb31d:~# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 1500 ...
   inet 127.0.0.1/8 scope host lo
11: eth0: <BROADCAST,UP,LOWER_UP> mtu 1500 ...
   inet 172.17.0.3/16 scope global eth0
```

Here, each container is assigned an internal IP address (e.g., `172.17.x.x`) within a private subnet.


### Network Topology: Connecting Containers Across Multiple Hosts

#### Topology Overview

Host A and Host B both have network interface 1 (em1) connected to the same physical switch on VLAN 101. By bridging Docker’s virtual network interfaces to this VLAN, Bridge 1 (on Host A) and Bridge 3 (on Host B) share the same physical network. As a result, Container 1, Container 3, and Container 4—connected through these bridges—can communicate directly with each other and with other physical machines in the same VLAN.

![Network topology diagram showing two physical hosts labeled Host A and Host B connected via network interface em1 to a shared VLAN 101. Each host contains Docker containers linked through virtual bridges. Host A shows Bridge 1 connecting Container 1 to the network, while Host B shows Bridge 3 connecting Containers 3 and 4. The diagram emphasizes how containers on different hosts can communicate through the shared physical network infrastructure](./topology.png "Detailed network topology showing container connectivity across multiple physical hosts")

### Ubuntu Example: Multi-Host Container Networking

To place containers from different hosts on the same physical network, you can create your own network bridge and bind Docker to it.

### Step 1: Create a Custom Bridge

Edit `/etc/network/interfaces` and add the following configuration:

```bash
auto br0
iface br0 inet static
address 192.168.7.31
netmask 255.255.240.0
gateway 192.168.7.254
bridge_ports em1
bridge_stp off
dns-nameservers 8.8.8.8 192.168.6.1
```

This creates a bridge named br0, linking it to the physical interface em1.
That means all containers attached to br0 will be directly connected to the same physical LAN as `em1`.


### Step 2: Bind Docker to the Bridge

Edit `/etc/default/docker` and append this line at the end:

```bash
# Docker Upstart and SysVinit configuration file
# Customize location of Docker binary (especially for development testing).
# DOCKER="/usr/local/bin/docker"
# Use DOCKER_OPTS to modify the daemon startup options.
# DOCKER_OPTS="--dns 8.8.8.8 --dns 8.8.4.4"
# If you need Docker to use an HTTP proxy, it can also be specified here.
# export http_proxy="http://127.0.0.1:3128/"
# This is also a handy place to tweak where Docker's temporary files go.
# export TMPDIR="/mnt/bigdrive/docker-tmp"

DOCKER_OPTS="-b=br0"
```

This tells Docker to use the new bridge `br0` instead of its default `docker0`.


### Step 3: Restart Docker

Restart the Docker service so the changes take effect:

```bash
sudo service docker restart
```

Now, containers started on this host will be directly bound to the physical network.


### Step 4: Verifying the Setup

List running containers:

```bash
root@ubuntudocker:~# docker ps
CONTAINER ID   IMAGE        COMMAND        CREATED       STATUS       PORTS
58b043aa05eb   desk_hz:v1   "/startup.sh"  5 days ago    Up 2 seconds 5900/tcp, 6080/tcp, 22/tcp
```

Check the bridge connections:

```bash
root@ubuntudocker:~# brctl show
bridge name bridge id           STP enabled interfaces
br0          8000.7e6e617c8d53  no          em1
                                             vethe6e5
```

Here, `br0` bridges the host’s physical interface (`em1`) with the container’s virtual interface (`vethe6e5`).
This means the container is now directly exposed to the same network as the host.


## Standardizing Development, Testing, and Production Environments

For most companies, building a complete PaaS platform is unnecessary and resource-intensive, while using Docker only as a personal sandbox can be too limited. A practical and efficient approach is to use Docker to standardize the development, testing, and production environments.

![A side-by-side architectural comparison of virtualization methods. On the left, traditional virtual machine architecture is depicted, showcasing multiple full guest operating systems, each with isolated binaries and libraries for applications. On the right, Docker container architecture is illustrated, where multiple applications operate on a single host operating system and share the Docker Engine layer. This diagram highlights the improved resource efficiency and reduced overhead associated with Docker containers compared to traditional virtual machines. The tone of the image conveys a sense of innovation and efficiency in modern computing practices.](./StandardizeWorkflow.png "Comparative architecture diagram illustrating efficiency gains of Docker containers versus traditional VMs")


### Resource Efficiency

* Docker containers are lightweight. On a powerful server, for example, an E5 CPU with 128 GB of RAM, you can easily run over 100 containers simultaneously.

* A shared file service such as Samba can be deployed (either on the host or in a dedicated container) to share users’ home directories.

* Each user’s home folder can be mapped to their workstation through Samba, allowing developers and testers on Windows machines to access the same files seamlessly.


### Unified Development and Testing Workflow

For each project team:

* The architect prepares a standardized container environment (including runtime, dependencies, and tools).
* Every developer gets their own container instance.

  * The user’s home directory is mounted into the container using the `-v` flag:

    ```bash
    $ docker run -v /home/dev_user:/home/dev_user project_env
    ```
When it’s time for testing, developers simply hand over their code. The test team starts a container using the same base image, mapping the test department’s home directory with:

    ```bash
    $ docker run -v /home/test_user:/home/test_user project_env
    ```

This ensures that both development and testing environments are identical, eliminating the classic “works on my machine” problem.


### Smooth Transition to Production

Once testing is complete:

* The testing team generates and shares their test report.
* The architect validates the container configuration.
* The deployment engineer then directly deploys the tested image and application code into the production environment.

Because every stage (dev → test → prod) uses the same container image, consistency is guaranteed, and deployments are fast, reliable, and scalable.


### Benefits

* Environment consistency across all stages.
* Reduced setup time for new developers and testers.
* Simplified deployment pipeline using the same container image.
* High scalability — horizontally expanding container instances is straightforward.

---

# Security

When evaluating Docker’s security, three main aspects are considered:

* Container-level security provided by Linux namespaces and control groups (cgroups)
* Docker daemon security, particularly its resistance to attacks
* Impact of kernel security enhancements on container safety

## Kernel Namespaces

Docker containers use Linux namespaces for process and resource isolation, similar to LXC. When a container starts, Docker creates a dedicated namespace and cgroup set for it. This ensures that processes inside a container are invisible to the host or other containers.

Each container has its own network stack and cannot access others’ sockets or interfaces unless explicitly configured (e.g., via shared ports or links). Containers communicate through the host’s virtual bridge, like physical machines through a network switch.

Namespaces have been part of the Linux kernel since version 2.6.15 (2008) and have proven stable through years of production use. The concept originated from OpenVZ (2005), a mature containerization project.


## Control Groups (cgroups)

Cgroups manage and limit system resources like CPU, memory, and disk I/O.
They ensure fair resource sharing and prevent overloaded containers from affecting the host.

Cgroups also help mitigate DDoS risks, which is vital for multi-tenant environments such as public or private PaaS platforms. Introduced in kernel version 2.6.24 (2008), cgroups are now a core part of Linux container management.


## Docker Daemon Protection

The Docker daemon requires root privileges, making its security critical, only trusted users should have access. Because Docker allows directory sharing between host and containers, improper configuration can expose the host filesystem. For example, mounting `/` from the host into a container gives potential full host access — a major risk.

Since version 0.5.2, Docker uses Unix sockets instead of TCP sockets for its REST API to reduce attack exposure. It’s recommended to secure remote access via VPN, stunnel, or HTTPS with certificates. Future improvements aim to:

* Map container root users to non-root host users to reduce privilege escalation risks.
* Run the Docker daemon without root privileges, using secure helper processes for specific privileged operations.

Ideally, Docker should run on a dedicated server, while all business applications run inside containers.


## Linux Capabilities

Linux capabilities (introduced in kernel 2.2) provide fine-grained permission control, replacing the all-powerful root model. For example, a web service needing to bind a low port only requires the `net_bind_service` capability, not full root rights.

By default, Docker containers run with a limited set of capabilities, disabling:

* Mount operations
* Direct socket access
* Filesystem and device modifications
* Kernel module loading

This ensures that even if an attacker gains root inside a container, their impact is limited. Docker follows a whitelist model, allowing only essential privileges, though users can customize these settings.


## Additional Security Features

Docker security can be further enhanced with existing Linux security frameworks:

* AppArmor, SELinux, TOMOYO, GRSEC, and PAX
* Hardened container templates (e.g., AppArmor-enabled Ubuntu or SELinux-enabled Red Hat images)
* Custom access control policies

These mechanisms strengthen container isolation without modifying Docker’s core.

## Summary

Overall, Docker is highly secure—especially when containers don’t run as root. Security can be further enhanced using Linux’s existing tools like AppArmor, SELinux, or GRSEC, or through custom kernel-level security mechanisms.

---

# Dockerfile

A Dockerfile allows users to create customized Docker images automatically through scripted instructions.


## Basic Structure

A Dockerfile consists of command lines (with optional comments starting with `#`) and usually includes four parts:

* Base image information
* Maintainer information
* Build instructions for modifying the image
* Startup instructions for running the container

**Example:**

```dockerfile
# This dockerfile uses the ubuntu image
# VERSION 2 - EDITION 1
# Author: docker_user
FROM ubuntu
MAINTAINER docker_user <docker_user@email.com>
RUN echo "deb http://archive.ubuntu.com/ubuntu/ raring main universe" >> /etc/apt/sources.list
RUN apt-get update && apt-get install -y nginx
RUN echo "\ndaemon off;" >> /etc/nginx/nginx.conf
CMD /usr/sbin/nginx
```

Each `RUN` command executes a command and adds a new image layer.
The final `CMD` specifies the default command when the container starts.


## Common Instructions

### FROM

```dockerfile
FROM <image>[:<tag>]
```

Specifies the base image (must be the first command). Multiple `FROM` lines can be used to create multiple images in one file.

### MAINTAINER

```dockerfile
MAINTAINER <name>
```

Sets the image maintainer information.

### RUN

```dockerfile
RUN <command>
RUN ["executable", "param1", "param2"]
```

Executes commands during image build. The first form runs in `/bin/sh -c`; the second uses `exec`.
Each `RUN` creates a new image layer.

### CMD

```dockerfile
CMD ["executable","param1","param2"]
CMD command param1 param2
CMD ["param1","param2"]
```

Specifies the default command when the container starts.
Only the last CMD takes effect. If a user provides a command when starting the container, it overrides `CMD`.

### EXPOSE

```dockerfile
EXPOSE <port> [<port>...]
```

Informs Docker which ports the container listens on.
Use `-P` when running a container to map these ports automatically.

### ENV

```dockerfile
ENV <key> <value>
```

Defines environment variables for later `RUN` commands or for use at runtime.

### ADD

```dockerfile
ADD <src> <dest>
```

Copies files from the build context or a URL into the container.
If `<src>` is a tar file, it will be automatically extracted.

### COPY

```dockerfile
COPY <src> <dest>
```

Copies files from the local context to the container.
Recommended over `ADD` for simple file copies.

### ENTRYPOINT

```dockerfile
ENTRYPOINT ["executable", "param1", "param2"]
ENTRYPOINT command param1 param2
```

Defines the main command that always runs when the container starts.
Unlike `CMD`, it cannot be overridden by user-provided commands (though arguments can be added).

### VOLUME

```dockerfile
VOLUME ["/data"]
```

Creates a mount point for external storage or data persistence (e.g., databases).

### USER

```dockerfile
USER <username|UID>
```

Specifies the user to run the container or subsequent `RUN` commands.
Use this to avoid running as root when not required.

### WORKDIR

```dockerfile
WORKDIR /path/to/workdir
```

Sets the working directory for `RUN`, `CMD`, and `ENTRYPOINT`.
Multiple `WORKDIR` lines build paths sequentially.

### ONBUILD

```dockerfile
ONBUILD [INSTRUCTION]
```

Adds a trigger that runs when the image is used as a base for another image.
For example:

```dockerfile
ONBUILD ADD . /app/src
ONBUILD RUN /usr/local/bin/python-build --dir /app/src
```

If another Dockerfile uses `FROM image-A`, these commands are automatically executed.


## Building Docker Images

Once you’ve written your Dockerfile, you can create an image using the `docker build` command.


### Basic Syntax

```bash
$ docker build [OPTIONS] PATH
```

This command reads the Dockerfile located in the specified path (including its subdirectories) and sends all its contents to the Docker daemon, which then builds the image.

Because everything in the directory is sent, it’s best to keep your build context clean — ideally containing only the Dockerfile and necessary files.

You can exclude unnecessary files by creating a .dockerignore file, where each line specifies a pattern of files or directories to ignore (similar to `.gitignore`).


### Tagging the Image

You can specify a tag for the image using the `-t` option:

```bash
$ sudo docker build -t myrepo/myapp /tmp/test1/
```

This builds an image from the `/tmp/test1/` directory and tags it as `myrepo/myapp`.


## Reconstructing a Dockerfile from an Image

If you have an existing image but not its Dockerfile, you can use CenturyLinkLabs’ tool [`dockerfile-from-image`](https://hub.docker.com/r/centurylink/dockerfile-from-image) to reverse-engineer a Dockerfile from an image’s metadata — similar to what `docker history` shows.

**Usage**

First, pull the tool image:

```bash
$ docker pull centurylink/dockerfile-from-image
```

Then, run it as follows:

```bash
$ docker run -v /var/run/docker.sock:/var/run/docker.sock \
centurylink/dockerfile-from-image <IMAGE_TAG_OR_ID> > Dockerfile.txt
```

Replace `<IMAGE_TAG_OR_ID>` with the target image name or ID.
The output (`Dockerfile.txt`) will contain a reconstructed Dockerfile.


**Example**

Reconstructing the official Ruby image:

```bash
$ docker pull ruby
$ docker run -v /var/run/docker.sock:/var/run/docker.sock centurylink/dockerfile-from-image ruby
```

**Example Output:**

```dockerfile
FROM buildpack-deps:latest
RUN useradd -g users user
RUN apt-get update && apt-get install -y bison procps
RUN apt-get update && apt-get install -y ruby
ADD dir:03090a5fdc5feb8b4f1d6a69214c37b5f6d653f5185cddb6bf7fd71e6ded561c in /usr/src/ruby
WORKDIR /usr/src/ruby
RUN chown -R user:users .
USER user
RUN autoconf && ./configure --disable-install-doc
RUN make -j"$(nproc)"
RUN make check
USER root
RUN apt-get purge -y ruby
RUN make install
RUN echo 'gem: --no-rdoc --no-ri' >> /.gemrc
RUN gem install bundler
ONBUILD ADD . /usr/src/app
ONBUILD WORKDIR /usr/src/app
ONBUILD RUN [ ! -e Gemfile ] || bundle install --system
```

This reconstructed file provides a good reference for understanding how the image was built or for customizing and extending it.

---

# Docker Architecture and Core Technologies

Docker is built on several key Linux kernel technologies:
Namespaces, Control Groups (cgroups), Union File Systems, and Container Formats.


## Virtual Machines vs. Containers

Traditional virtual machines (VMs) rely on a hypervisor that emulates an entire hardware environment for each guest operating system. This provides full isolation but also introduces significant resource overhead — each VM needs its own OS instance, consuming CPU, memory, and storage.

In contrast, Docker containers share the host operating system’s kernel. For example, if both the host and guest are running Linux, the containerized applications can directly leverage the host’s execution environment without duplicating it, leading to greater efficiency.


## Linux Virtualization Mechanisms

In an OS, applications share system resources such as the kernel, file system, networking, PIDs, UIDs, IPC, memory, disk, and CPU. To achieve container-level virtualization, the system must provide:

* Resource limitations — control over CPU, memory, disk I/O, and network I/O.
* Process isolation — separation of file systems, process IDs, users, and inter-process communication (IPC).

While resource limitation can be achieved through kernel-level mechanisms, complete isolation requires deep OS support — provided by Linux namespaces and control groups (cgroups).


## Containers: Lightweight Isolation

With Linux namespaces, developers can run processes in isolated environments that appear to have their own independent system resources. Each container shares the same kernel but operates in its own namespace, unable to see or interfere with other containers or host processes.

* Namespaces handle permission and visibility isolation.
* Control groups (cgroups) manage resource allocation and limits.

Together, these technologies form the foundation of Docker containers, delivering lightweight, efficient, and secure process-level virtualization.


## Docker Architecture and Namespaces

### Architecture

Docker uses a client-server (C/S) model. The Docker daemon acts as the server, handling requests from the Docker client such as creating, running, and distributing containers.

![Side-by-side architectural diagram comparing Docker client-server communication with traditional virtualization. On the left, multiple guest operating systems each require dedicated CPU, memory and storage resources through a hypervisor layer. On the right, Docker containers communicate through a single Docker daemon that efficiently shares host OS resources. Key elements show Docker client CLI tools interacting with the daemon via socket or REST API. The diagram emphasizes streamlined resource management and improved communication efficiency in the Docker architecture, with a modern, technical aesthetic that suggests enterprise-level reliability.](./Docker_Architecture.png "Comparative architecture diagram showing Docker client-server model versus traditional virtualization")


Client and daemon can run on the same host or communicate remotely via socket or RESTful API.

The daemon runs in the background, while the client provides command-line tools for user interaction.


### Namespaces

Namespaces are a key Linux kernel feature that provides isolation. Each container runs in its own namespace, making it appear as a separate operating system, ensuring containers don’t interfere with each other.

* PID Namespace – Isolates process IDs so containers can have identical PIDs independently. Each container’s processes are children of the Docker process, supporting nested containers.
* NET Namespace – Provides isolated networking with independent network interfaces, IP addresses, routing tables, and `/proc/net` directories. Docker connects container virtual NICs to the host via the `docker0` bridge using `veth` pairs.
* IPC Namespace – Isolates interprocess communication (semaphores, message queues, shared memory). Each IPC resource includes a unique namespace identifier.
* MNT Namespace – Isolates the file system view. Like `chroot`, but each container sees its own mount points listed in `/proc/mounts`.
* UTS Namespace – Allows each container to have its own hostname and domain name, making it appear as a separate network node.
* USER Namespace – Enables containers to have independent user and group IDs, allowing processes to run as different users from those on the host system.


## Control Groups (cgroups)

Control groups, or cgroups, are a Linux kernel feature used to isolate, limit, and monitor shared resources such as CPU, memory, and disk I/O among processes.

This prevents resource contention when multiple containers run simultaneously.

Originally developed by Google engineers in 2006, cgroups have been supported since Linux kernel 2.6.24. They allow Docker to precisely allocate and control system resources for each container.


## Union File System (UnionFS)

UnionFS is a layered, lightweight, high-performance file system that allows multiple directories to be merged into a single virtual filesystem.

It supports stacking changes as layers, enabling file system modifications to be applied incrementally. In Docker, images are built on UnionFS, allowing inheritance through layers:

* Base images serve as the foundation for application-specific images.
* Multiple containers can share common read-only layers, while each maintains its own writable layer, improving storage efficiency.

Docker commonly uses AUFS (Another UnionFS), which supports read-only, read-write, and whiteout (deletion) permissions per branch. Other supported UnionFS types include AUFS, btrfs, vfs, and DeviceMapper.


## Container Formats

Initially, Docker used LXC as its container format. Starting from version 1.20, Docker introduced libcontainer as the new default format, enabling more native and flexible container management. Support for additional container formats continues to evolve.


## Docker Network Implementation

Docker’s networking is built on Linux network namespaces and virtual network interfaces (particularly veth pairs). Understanding these concepts helps clarify how Docker connects containers.


### Basic Principle

Every device that communicates on a network needs at least one interface — physical or virtual — to send and receive data. When communication between different subnets is needed, routing is required.

In Docker, network interfaces are virtual, which improves performance. Data packets are copied directly between virtual interfaces in the kernel, avoiding physical hardware delays.

Each container gets its own virtual network interface, connected to the host via a veth pair — two linked interfaces acting like a cable between host and container.


### Network Setup Steps

When Docker creates a container, it performs the following steps:

1. Creates a veth pair — one end in the host, one in the container.
2. Connects the host side to the default bridge interface (`docker0`) and assigns it a name like `veth65f9`.
3. Places the container side inside the container namespace as `eth0`.
4. Assigns an IP from the bridge network and sets a default route via `docker0`.

Once complete, the container can use `eth0` to communicate with other containers and external networks.


### Network Modes (`--net` options)

You can control the container’s network mode with the `--net` flag during `docker run`:

* `--net=bridge` (default):
  Connects to Docker’s default bridge network.

* `--net=host`:
  The container shares the host’s network stack (no isolation).
  It can access host interfaces and low-numbered ports directly — powerful but risky.
  With `--privileged=true`, it can even modify the host’s network settings.

* `--net=container:<NAME_or_ID>`:
  Shares another container’s network stack — both share the same IP and ports, and can communicate via the loopback interface.

* `--net=none`:
  Creates a network namespace but does not configure networking.
  The user can manually set it up.


### Manual Network Configuration Example

Using `--net=none`, you can manually configure a container’s network to see how Docker does it internally.

1. Start a container without a network:

   ```bash
   $ sudo docker run -i -t --rm --net=none ubuntu /bin/bash
   ```

2. Find its process ID (PID) and create a symbolic link for its network namespace:

   ```bash
   $ sudo docker inspect -f '{{.State.Pid}}' 63f36fc01b5f2778
   $ pid = 2778
   $ sudo mkdir -p /var/run/netns
   $ sudo ln -s /proc/$pid/ns/net /var/run/netns/$pid
   ```

3. Check the bridge’s IP and subnet:

   ```bash
   $ ip addr show docker0
   ```

4. Create a veth pair and attach one end to `docker0`:

   ```bash
   $ sudo ip link add A type veth peer name B
   $ sudo brctl addif docker0 A
   $ sudo ip link set A up
   ```

5. Move the other end into the container and configure it:

   ```bash
   $ sudo ip link set B netns $pid
   $ sudo ip netns exec $pid ip link set dev B name eth0
   $ sudo ip netns exec $pid ip link set eth0 up
   $ sudo ip netns exec $pid ip addr add 172.17.42.99/16 dev eth0
   $ sudo ip netns exec $pid ip route add default via 172.17.42.1
   ```

This replicates Docker’s automatic networking setup. When the container exits, its network namespace and interfaces are automatically removed.

---

# Docker Command Reference

## Basic Syntax

```
docker [OPTIONS] COMMAND [arg...]
```

Docker commands manage both the daemon and containers/images via the CLI.

## Common Option

| Option | Description |
| ------ |:-----------:|
| -D=true | Using debug mode, default value as false |
| -H, --host | Bind to a specific host: tcp://host:port or unix:///path/to/socket |
| --api-enable-cors=true | Enable CORS headers in the remote API, default value as false |
| -b="" | Attach containers to an existing bridge; set to 'none' to disable networking. |
| --bip="" | Assign a specific subnet (CIDR) to docker0 |
| -d=true | Using daemon mode, default value as false |
| --dns="" | Specify a DNS server for containers |
| -g="" | Set Docker’s root directory (default: /var/lib/docker) |
| --icc=true | Enable communication between containers, default value as true |
| --ip=""| Default IP for port binding (default: 0.0.0.0) |
| --iptables=true | Docker is prohibited from adding new iptables rules, default value as true |
| --mtu=VALUE| Set container network MTU (default: 1500) |
| -p=""| PID file path (default: /var/run/docker.pid) |
| -s=""| Specify the storage driver |
| -v=true| Output version information and exit, default value as false |
| --selinux-enabled=true| Enable SELinux support, default value as false. SELinux currently does not support the BTRFS storage driver |

## Key Docker Commands

| Option | Description |
| ------ |:-----------:|
| docker attach | Attach to a running container |
| docker build | Build an image from a Dockerfile |
| docker commit | Create a new image from a container’s changes |
| docker cp | Copy files from a container to the host |
| docker diff | Show changes in a container’s filesystem |
| docker events | Stream real-time events from the server |
| docker export | Export a container’s filesystem as a tar archive |
| docker history | Show an image’s history |
| docker images | List available images |
| docker import | Create an image from a tarball or directory |
| docker info | Display system-wide information |
| docker inspect | Show detailed information on containers or images |
| docker kill | Forcefully stop a running container |
| docker load | Load an image from a tar archive |
| docker login | Log in to a Docker registry |
| docker logout | Log out from a Docker registry |
| docker logs | Fetch container logs |
| docker pause | Pause all processes within a container |
| docker port | Show port mappings for a container |
| docker ps | List running containers |
| docker pull | Download an image from a registry |
| docker push | Upload an image to a registry |
| docker restart | Restart a running container |
| docker rm | Remove one or more containers |
| docker rmi | emove one or more images |
| docker run | Create and start a container |
| docker save | Save an image to a tar file |
| docker search | Search for images on Docker Hub |
| docker start | Start a stopped container |
| docker stop | Stop a running container |
| docker tag | Tag an image with a new name |
| docker top | Display running processes inside a container |
| docker unpause | Resume paused container processes |
| docker version | Display Docker version information |
| docker wait | Wait until a container exits, then print its exit code |

## A diagram to summarize Docker commands

![Schematic summarizing common Docker CLI commands and their effects, mapping commands such as build, run, pull, push, images, ps to actions on images, containers and registries and illustrating client to daemon interactions. Diagram is a concise command reference layout intended for quick orientation. Tone informational and utilitarian.](./Docker_Command_Diagram.png)