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

The VECTR installer is the newest and easiest installation method.  It is split into 3 separate scripts.

```
vectr-install.sh
vectr-deploy.sh
vectr-shared-methods.sh
```

vectr-install asks the user a series of questions or verifies the contents of a .env file if one is provided (this env file is a VECTR install configuration file).

vectr-deploy uses the .env VECTR install configuration file created by vectr-install to actually deploy VECTR files into its final deployment folder. It performs a number of access checks and verifies the release. It can also help generate self-signed certs.

vectr-shared-methods provides shared functionality to both scripts

### Manual Deployment

Manual deployment of VECTR is unsupported.  It's far too complex to support and keep up to date with regular breaking development changes happening to rapidly increase the product's core functionality.  It's possible using the scripts as a guideline and manually configuring all accompanying files, but you better be a completely self-sufficient web application and linux magician. 

### VECTR Installer Script Detailed Steps

1. Installer checks https://github.com/SecurityRiskAdvisors/VECTR for vectr-install.sh version and compares to current. If newer version found, asks user to upgrade.
1. The run user is identified if possible, this is used to set file ownership and perform various file system actions throughout the installation process
1. The current folder is scanned for existing .env files (VECTR configuration), if found it asks the user to confirm a new install. (For reference, specifying the -e flag will use an existing installation for upgrade/modification)
1. Input is accepted from the user for VECTR configuration OR an existing .env file is used and selected options are displayed before asking the user to continue
1. Continuing with the installation process writes VECTR configuration to an .env file and then launches the vectr-deploy.sh script (VECTR Deployment Detailed Steps)


### VECTR Deployment Script Detailed Steps

1. Installer checks to see if you're running a recent enough version of Docker.  
1. Installer checks if you have curl installed (Ubuntu does not by default).
1. Verify the OS user specified in .env file (provided by installer questionnaire) is actually a user on the OS
1. Verify that VECTR deployment directory exists and if not, make a new directory
1. Check VECTR download_temp directory exists and create it if not. This is located in the same directory as the installer scripts, it's needed for downloading and/or extracting release packages.
1. Check VECTR download_temp directory permissions for VECTR user account and attempt to fix if necessary.
1. Get VECTR Release URL from github for pulling down latest VECTR Release Download package (if not in offline mode).
1. Get VECTR Release Zip file name for comparison and storing in ENV file once VECTR is successfully deployed. This is used by the installer in the future to check if newer VECTR releases have been made.
1. If release file on disk not specified, check to see if the latest VECTR version was previously installed or downloaded, download if doesn't exist or not up to date
1. Extract VECTR release zip file if extracted folder doesn't exist in download_temp
1. Verify extracted VECTR release files in download_temp folder to make sure everything we need is there
1. Copy extracted VECTR release files from download_temp to VECTR deploy directory.
1. Generate self-signed SSL certs if needed or copy provided SSL certs certs to correct config dir in VECTR deploy directory
1. Quick verify SSL certs using OpenSSL/SHA256
1. Write the SSL cert location in the permanent VECTR deploy config directory to the VECTR configuration .env file
1. Verify .env file write completed successfully by checking for SSL cert location
1. Modify VECTR deploy directory configuration files to match supplied env settings if not already set. (This modifies *.yml docker files to match what is in the .env installer configuration file)
1. Verify YAML configuration changes made by previous step.
1. Check VECTR deployment directory permissions for VECTR user account and attempt to fix and recheck as needed.
1. Edit /etc/hosts to add supplied VECTR hostname and 127.0.0.1 if doesn't exist
1. Mark VECTR_INSTALLED_VERSION in env file supplied so this can be used to compare against what is actually installed when performing updates
1. Output docker compose command to start running VECTR web application
