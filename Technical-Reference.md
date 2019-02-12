## Common Components

* VECTR Tomcat Docker Container
* VECTR Mongo Docker Container
* VECTR Installation scripts
* VECTR Installation configuration file
* VECTR Release Package

## Environment

VECTR uses Docker containers and the docker-compose tool to setup a consistent running environment.  There are a number of different services that contribute to VECTR working as a whole, and as a result, a bare metal installation is too complex for us to support.

### Host

Our VECTR deployments are typically run on linuxs host for ease of use with the required tooling and better Docker support.  OS X or Windows installations may be possible but are not officially supported.  Amazon AWS Ubuntu EC2 instances are commonly used to host VECTR deployments. 

### Network Access

The VECTR installation scripts require network access to check both the installer version and the VECTR release version.  

Outbound port 80, 81, and possibly 443 requests are made to github.

The VECTR docker container makes outbound package manager calls to update its containerized linux instances and may use the HKP protocol to request keys for updated debian/ubuntu packages.

### Access Privileges

sudo/admin access is required on the host machine to run docker

VECTR requires access to its deploy directory, its installation directory, and its data directory location



## What the Installer Does/Manual VECTR Deployment

### Installer Functionality Summary

The VECTR installer is split into 3 separate scripts.

```
vectr-install.sh
vectr-deploy.sh
vectr-shared-methods.sh
```

vectr-install asks the user a series of questions or verifies the contents of a .env file if one is provided (this env file is a VECTR install configuration file).

vectr-deploy uses the .env VECTR install configuration file created by vectr-install to actually deploy VECTR files into its final deployment folder. It performs a number of access checks and verifies the release. It can also help generate self-signed certs.

vectr-shared-methods provides shared functionality to both scripts


### VECTR Installer Detailed Steps

1. Installer checks https://github.com/SecurityRiskAdvisors/VECTR for vectr-install.sh version and compares to current. If newer version found, asks user to upgrade.
1. The run user is identified if possible, this is used to set file ownership and perform various file system actions throughout the installation process
1. The current folder is scanned for existing .env files (VECTR configuration), if found it asks the user to confirm a new install. (For reference, specifying the -e flag will use an existing installation for upgrade/modification)
1. Input is accepted from the user for VECTR configuration OR an existing .env file is used and selected options are displayed before asking the user to continue
1. Continuing with the installation process writes VECTR configuration to an .env file and then launches the vectr-deploy.sh script (VECTR Deployment Detailed Steps)


### VECTR Deployment Detailed Steps

1. Installer checks to see if you're running a recent enough version of Docker.  
1. Installer checks if you have curl installed (Ubuntu does not by default).
