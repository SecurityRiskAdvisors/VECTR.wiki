## Software Requirements/Dependencies

* CentOS 7+ (Other versions might work as well)
* curl
* docker-ce
* docker-compose

## Installation Process

Please install CentOS 7+ on your Host or VM prior to beginning these installation steps.  You should have some knowledge of linux, hosted web applications, and Docker prior to this install or it may be difficult to complete.  You will need a user account with sudo privileges.


### Install Dependencies

(Content from
https://github.com/NaturalHistoryMuseum/scratchpads2/wiki/Install-Docker-and-Docker-Compose-(Centos-7))

Run the following in a terminal:
```bash
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

sudo yum install docker-ce 

sudo systemctl enable docker.service

sudo systemctl start docker.service

sudo yum install epel-release

sudo yum install -y python-pip

sudo pip install --upgrade pip

sudo pip install docker-compose

sudo yum upgrade python*
```

### Install VECTR

[Follow the remaining installation instructions here](https://github.com/SecurityRiskAdvisors/VECTR/wiki/Installation#vectr-installation-instructions)