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

# Uninstall:
The **Docker Engine, CLI, containerd, and Docker Compose** packages:


`sudo apt-get purge docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-ce-rootless-extras`  

Images, containers, volumes, or custom configuration files on your host **aren't automatically removed**. To delete all **images, containers,** and **volumes**:


`sudo rm -rf /var/lib/docker`
`sudo rm -rf /var/lib/containerd`  

You have to delete any edited configuration files manually.