SAMPLE ENV FILE, NOT FOR USE

**vectr-community.env**
```bash

# ----------------------------------------------------------------------------------
# ---- You can change these vars prior to installation, don't change after ---------
# ----------------------------------------------------------------------------------

# ---- Owner of downloaded files and VECTR's deploy directory
VECTR_OS_USER=vectr

VECTR_HOSTNAME=sravectr.internal
VECTR_PORT=8081
MONGO_PORT=27018

# ---- SSL Cert for VECTR, this will be populated later if you do not specify now
VECTR_SSL_CRT=/home/vectr/vectr-community/app/config/ssl.crt
VECTR_SSL_KEY=/home/vectr/vectr-community/app/config/ssl.key


# ----------------------------------------------------------------------------------
# ---- Only change these vars if you absolutely know what you're doing -------------
# ----------------------------------------------------------------------------------

VECTR_DEPLOY_DIR=/home/vectr/vectr-community
VECTR_DATA_DIR=/home/vectr/vectr-community/data

TAXII_CERT_DIR=/home/vectr/vectr-community/taxii/certs
CAS_DIR=/home/vectr/vectr-community/cas

VECTR_CERT_COUNTRY=US
VECTR_CERT_STATE=PA
VECTR_CERT_LOCALITY=Phila
VECTR_CERT_ORG=SRA

VECTR_NETWORK_SUBNET=10.0.27.0/24
VECTR_NETWORK_NAME=vectr_bridge

VECTR_TOMCAT_CONTAINER_NAME=vectr_tomcat
VECTR_MONGO_CONTAINER_NAME=vectr_mongo

# ----------------------------------------------------------------------------------
# ---- Don't manually change these variables.  If you do, it could break everything 
# ----------------------------------------------------------------------------------

VECTR_RELEASE_URL=https://github.com/SecurityRiskAdvisors/VECTR/releases/latest
VECTR_DOWNLOAD_TEMP=download_temp
VECTR_INSTALLER_VER=1
VECTR_INSTALLED_VERSION=ce_4.4.7_20190106.zip
```

Description of contents:

**VECTR_OS_USER** - used to specify user ownership of various deployment directories, also determines default home directory for deployment which can be overridden

**VECTR_HOSTNAME** - hostname used by VECTR. used to generate self signed certs if certs aren't provided, also modifies /etc/hosts on the docker host so that you can access your VECTR instance easier.  If you change this, you'd need to change your certs and your /etc/hosts file

**VECTR_PORT** - The port on which the VECTR docker tomcat container listens for HTTP connections, defaults to 8081

**MONGO_PORT** - The port on which the VECTR docker mongo container listens for db connections, defaults to 27018.  This is open to the host in case you're trying to connect a BI or mongo database browsing tool like robo3t

**VECTR_SSL_CRT** - The VECTR SSL CRT if specified from another location.  On first run of the installer this will be copied from its specified location into the vectr deploy config folder and renamed.  Your original files will not be modified or used.  After first run this should permanently point to the ssl.crt file in the vectr deploy config folder.

**VECTR_SSL_KEY** - The VECTR SSL KEY if specified from another location.  On first run of the installer this will be copied from its specified location into the vectr deploy config folder and renamed.  Your original files will not be modified or used.  After first run this should permanently point to the ssl.crt file in the vectr deploy config folder.

**VECTR_DEPLOY_DIR** - This is where VECTR and its services are actually deployed.  The docker containers use files from this folder.  VECTR configuration files exist in this folder as well.

**VECTR_DATA_DIR** - This is the location where VECTR's mongo database will persist its data.

**TAXII_CERT_DIR** - This is not used for now, leave it as-is.

**CAS_DIR** - The next release of VECTR will have a different authentication service to allow for easier enterprise integration. This will be the location of where that will reside on disk.

**VECTR_CERT_COUNTRY** - Self-signed cert country, you can leave this as-is since it's just for self-signed certs. Only change if necessary for your use. Not used if you specify certs.

**VECTR_CERT_STATE** - Self-signed cert state.

**VECTR_CERT_LOCALITY** - Self-signed cert state.

**VECTR_CERT_ORG** - Self-signed cert organization.

**VECTR_NETWORK_SUBNET** - This specifies a docker network subnet for VECTR. Change this if you end up with network errors or you're running multiple VECTR instances.

**VECTR_NETWORK_NAME** - VECTR network name, only needs to be modified if you're putting this on an existing docker network or running multiple VECTR instances on the same machine.

**VECTR_TOMCAT_CONTAINER_NAME** - VECTR tomcat container name, only needs to be modified if you're running multiple VECTR instances on the same machine.

**VECTR_MONGO_CONTAINER_NAME** - VECTR mongo container name, only needs to be modified if you're running multiple VECTR instances on the same machine.
