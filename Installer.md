# Prerequisites:
Uninstall old versions,  
Before you can install Docker Engine, you need to **uninstall** any **conflicting packages**.

Distro maintainers provide unofficial distributions of Docker packages in APT. You must uninstall these packages before you can install the official version of Docker Engine.  
`for pkg in docker.io docker-doc docker-compose docker-compose-v2 podman-docker containerd runc; do sudo apt-get remove $pkg; done`  
Images, containers, volumes, and networks stored in /var/lib/docker/ aren't automatically removed when you uninstall Docker.  

# Install:
Set up docker's repository.  

`# Add Docker's official GPG key:`
`sudo apt-get update`
`sudo apt-get install ca-certificates curl`
`sudo install -m 0755 -d /etc/apt/keyrings`
`sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc`
`sudo chmod a+r /etc/apt/keyrings/docker.asc`

`# Add the repository to Apt sources:`
`echo \`
  `"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \`
  `$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \`
  `sudo tee /etc/apt/sources.list.d/docker.list > /dev/null`
`sudo apt-get update`

To install the **latest version**, run:

`sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`

You have **now** **successfully installed** and **started Docker Engine**.


***
# Post-installation:
To **automatically** **start** **Docker** and **containerd** on **boot** for other Linux distributions using **systemd**, run the following commands:

`sudo systemctl enable docker.service`
`sudo systemctl enable containerd.service`  



**Log rotation:**
By default, Docker captures the standard output (and standard error) of all your containers, and writes them in files using the JSON format.
1. Docker Log File Path  
The log files for Docker containers are typically stored in the following path:  

`/var/lib/docker/containers/<container-id>/<container-id>-json.log`

Each container has its own log file in this directory. Replace <container-id> with the specific ID of the container.  

2. Path and Opening daemon.json
The daemon.json file is used to configure Docker settings and is usually located here:   
`/etc/docker/daemon.json`
To edit this file using Vim, you can use the following command:
`sudo vim /etc/docker/daemon.json`  

3. Configuring Log Rotation in daemon.json
To set up log rotation, you can add the configuration below to the daemon.json file. If the file doesn’t exist, create it first, then add the following content:  

`{`
  `"log-driver": "json-file",`
  `"log-opts": {`
    `"max-size": "10m",`
    `"max-file": "3"`
  `}`
`}`

* max-size: Specifies the maximum size for each log file. In this example, each log file will be up to 10 MB.
* max-file: Specifies the maximum number of log files to retain. Here, Docker will keep a maximum of 3 log files, deleting older ones as necessary.

4. Restarting the Docker Service
After making changes to daemon.json, restart the Docker service to apply the settings:

`sudo systemctl restart docker`

***

# Uninstall:
The **Docker Engine, CLI, containerd, and Docker Compose** packages:


`sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-ce-rootless-extras`  

Images, containers, volumes, or custom configuration files on your host **aren't automatically removed**. To delete all **images, containers,** and **volumes**:


`sudo rm -rf /var/lib/docker`
`sudo rm -rf /var/lib/containerd`  

You have to delete any edited configuration files manually.