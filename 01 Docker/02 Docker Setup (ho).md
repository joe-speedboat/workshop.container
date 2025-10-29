# Docker Setup
In March 2017, Docker released Docker Enterprise Edition (EE), merging their previous enterprise offering of Docker Datacenter and renaming their free offering to Docker Community Edition (CE).

Docker Inc. positions CE for development and Docker EE for business-critical deployments. In this article, we’ll dive deeper into the differences between Docker CE and Docker EE, so you can identify the best option for your project as it stands today, and the best option for your project as it matures.

Since few years, Red Hat goes it's own way to manage Docker containers.
To not confuse anybody for this entry level course, we use docker only today, later on we can look into the Red Hat way of containers...
Red Hat uses Podman, Buildyah and Skopeo.

![enter image description here](https://github.com/joe-speedboat/workshop.container/raw/main/images/docker_vs_podman.jpg)

## Docker CE vs EE: An Overview
Docker CE is a free and open source containerization platform. It is a rebranded version of the Docker open source solution that has been freely available since the launch of Docker in 2013.

CE can run on Windows 10 and Mac, on Azure and AWS, as well as CentOS, Debian, Fedora, and Ubuntu. CE can be downloaded directly from the Docker Store.

Docker EE, on the other hand, is a premium version of CE. Docker EE is an integrated, fully supported, and certified container platform that runs on Red Hat Enterprise Linux (RHEL), SUSE Linux Enterprise Server (SLES), Oracle Linux, Ubuntu, Windows Server 2016, as well as Azure and AWS.

## Setup a Docker CE host on AlmaLinux/Rocky Linux 9 (ho)
This user can be used later on to manage Docker, but will have no privileges to manage the underlying operating system.

### Configure Firewalling
```bash
dnf -y install firewalld
systemctl enable firewalld --now
firewall-cmd --permanent --zone=public --set-target=ACCEPT
firewall-cmd --zone=public --add-masquerade --permanent
firewall-cmd --reload
```

### Install Docker CE
```bash
# Install required packages
dnf -y install dnf-plugins-core

# Add Docker repository
dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

# Install Docker CE
dnf -y install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

# Start and enable Docker
systemctl start docker
systemctl enable docker

# Verify installation
docker --version
docker compose version
```
### Create Docker Admin
```
useradd dadmin
usermod -aG docker dadmin
```

### Docker Compose
Docker Compose is now included as a plugin with the Docker installation above. 
You can use it with the `docker compose` command (note: no hyphen).

For legacy compatibility, you can still install the standalone version:
```bash
# Optional: Install standalone docker-compose (legacy)
test -d $HOME/bin || mkdir $HOME/bin
curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o $HOME/bin/docker-compose
chmod +x $HOME/bin/docker-compose

# Add to PATH if needed
echo 'export PATH=$HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

### Install helpers

```bash
dnf -y install vim tar wget jq git bash-completion lsof
```

<!--stackedit_data:
eyJoaXN0b3J5IjpbMTIwMjMxNDI3Nl19
-->