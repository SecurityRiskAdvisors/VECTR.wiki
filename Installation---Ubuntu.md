## Software Requirements/Dependencies

* Ubuntu 18.04 (16.04 also supported, 19.10 **not supported** )
* curl
* docker-ce
* docker-compose
* unzip

## Installation Process

Please install Ubuntu 18.04 on your Host or VM prior to beginning these installation steps.  You should have some knowledge of linux, hosted web applications, and Docker prior to this install or it may be difficult to complete.  


### Install Dependencies

**WARNING!** Ubuntu's Software center installs the Docker-ce SNAP package. Don't use this, use apt manually. If you've installed the SNAP package, you're mostly own your own.  The SNAP package requires additional user account and group editing to get fully functioning.  You'll need to uninstall it, run docker.help and modify a number of user settings prior to reinstallation.  We prefer the apt install solution which follows as it aligns more closely with Mint and other distributions:

(Content from
https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04)

Run the following in a terminal:
```bash
sudo apt-get install curl

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"

sudo apt update

sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose unzip

sudo systemctl enable docker
```

### Install VECTR

[Follow the remaining installation instructions here](https://github.com/SecurityRiskAdvisors/VECTR/wiki/Installation#vectr-installation-instructions)