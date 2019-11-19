## Hardware Requirements

* Internet Connection
* 2+ cores recommended
* minimum 4gb ram
* 2gb+ free space on top of OS install

If using AWS t3a.medium or equivalent instance type recommended

## Video Guides

[Installing VECTR on Ubuntu LTS using the VECTR installer](https://youtu.be/SU6ZFwVyx7E)

## Linux Distribution-specific Dependency Installation Instructions

[Linux Mint Dependency Installation (Recommended)](https://github.com/SecurityRiskAdvisors/VECTR/wiki/Installation---Linux-Mint)

[Ubuntu Dependency Installation](https://github.com/SecurityRiskAdvisors/VECTR/wiki/Installation---Ubuntu)

[CentOS Dependency Installation](https://github.com/SecurityRiskAdvisors/VECTR/wiki/Installation-CentOS)

## VECTR Details

VECTR is a large web application and associated ecosystem.  For easiest installation the VECTR machine requires internet access for Docker containers to update, and for the installer to download files from the VECTR github as needed.  This is a complex installation and the installer tries to take into account edge cases, but some linux expertise and troubleshooting may be required in your specific environment.  


## VECTR Installation Instructions

Clone the VECTR git repository into a folder where VECTR's installation helper and install configuration files will live.  This is a permanent directory, separate from where VECTR will be deployed and is meant to help with staging the install so that the application is easier to upgrade in place.

Using the example of 'vectr-staging' in my home directory, I would run the following in a terminal:
```bash
git clone https://github.com/SecurityRiskAdvisors/VECTR.git ~/vectr-staging/
```

OR

Download the repo manually from here into a permanent VECTR installation helper folder:

[VECTR Repository Zip](https://github.com/SecurityRiskAdvisors/VECTR/archive/master.zip)

Run in terminal to verify that the installation files are executable (from within the VECTR installation helper folder):
```bash
chmod +x *.sh
```

Start the installer with sudo:
```bash
sudo ./vectr-install.sh
```

Follow the prompts to install VECTR.  Read the final output of the installer for instructions on starting the docker network and then accessing the site.

Your final output will vary depending on options selected, but in my case the final output is something like this:
```
-------------------- INSTALLATION COMPLETE -----------------------
 # NOTE: cd to your vectr deploy app directory (ex: cd /home/thebleucheese/vectr/app) then run the following command:

sudo docker-compose -f docker-compose.yml -f devSsl.yml -p vectr up -d

 # NOTE: VECTR will take 2-5 minutes to deploy for the first time. 
 #  Once deployed you may visit https://sravectr.internal:8081
```

## Troubleshooting/Advanced Installation

If you have a very locked down internal network or are performing an advanced installation, please see the [VECTR Technical Reference](https://github.com/SecurityRiskAdvisors/VECTR/wiki/Technical-Reference) for environment and configuration details