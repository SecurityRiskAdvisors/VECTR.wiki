## Upgrading VECTR

VECTR is a suite of services and components which can be hosted in various environments. Docker helps make it a lot easier to update, but upgrading an existing installation in place can still be challenging.  As a result, we'll discuss a few different options for upgrading, noting their safety and level of risk.  The safest upgrade path is relatively easy to accomplish.

[Note: Upgrading from 5.1.3 to 5.1.4 - Easier minor version upgrade process](#513-to-514)

### UPGRADE VERSION WARNING

![WARNING](https://placehold.it/15/f03c15/000000?text=+) **WARNING FOR USERS UPGRADING FROM V5.0.\* OR EARLIER**

Prior to the VECTR 5.1+ release, VECTR used a different authentication back-end service.  The new service (CAS) is incompatible with user data and credentials from the old service.  If you are upgrading an existing installation prior to 5.1 you will need to perform additional steps to reset your user account to default credentials so you can login.

1. Stop your VECTR docker containers and backup your VECTR data directory by copying the contents of it to a safe backup location (or perform a mongodump into a shared docker volume)  

1. Restart your VECTR docker containers and run `sudo docker ps -a` on your host to get the container name of your VECTR mongo container.  You should see something like the following case where `sravectr_mongo` is my container name:

```bash
CONTAINER ID    IMAGE                   COMMAND                 NAMES
bb9eaa6a6030    vectr_tomcat:latest     "catalina.sh run"       sravectr_tomcat
bb9daaabbc33    mongo:3.4               "docker-entrypoint.s…"  sravectr_mongo
```


3. To delete your old user db run the following command with your actual VECTR mongo container name in the correct argument position:
`sudo docker exec -it <YOUR_VECTR_MONGO_CONTAINER_NAME> mongo SRAUSERDB --eval "printjson(db.dropDatabase());"` 

4. Stop your VECTR mongo containers and continue with upgrade instructions below if you received an OK message.  The new authentication service will create a new default user account and you will be able to create additional accounts in the system.

Note: if you see a message saying "Hi, admin.  You have successfully logged into the SRA SSO. However, you are seeing this page because CAS does not know about your target destination and how to get you there.", just wait a minute and try navigating to the site again.


### Important VECTR Upgrade Concepts:

**Database Migrations** - When you upgrade VECTR in place you may see a screen that requires you to upgrade your data.  Behind the scenes this runs scripts that manipulate your data to make sure your database matches the latest schema version.  This must be done for every session database including the template database (GoldStandard).  It will prompt a user to perform this task.  In the future there are plans to perform this task automatically on update.

**VECTR Configuration** - With each subsequent VECTR version different configuration data may be included and required by the application.  As a result of this, upgrading an existing VECTR installation may not be as simple as overwriting *.war files.  The VECTR installer tries to account for this by templating configuration files and saving your settings to overwrite on updated configuration files.

**VECTR Data** - Your data is stored in MongoDB files.  The data path should be noted in VECTR's docker-compose.yml file.  All upgrade paths should attempt to preserve this data whether it's through the installer script or manually upgrading.  


## Possible Upgrade Paths

* Parallel deployment with existing data (safest and **_HIGHLY RECOMMENDED_**)
* Manual update (moderately safe, but for experienced/advanced operators only)
* Installation script upgrade (risky, only available for certain install types)

## Parallel Deployment Upgrade

**_RECOMMENDED UPGRADE PATH_**

For a parallel deployment upgrade we're going to stop our existing VECTR instance, copy our VECTR data directory somewhere safe, then install a new instance of VECTR and prior to starting that new instance we're going to move our old VECTR data copy into our new VECTR data directory.  Then we're going to start up our new VECTR instance and verify everything works and contains all of our data before archiving our old VECTR instance.

1. Shut down your existing VECTR installation.  Use docker stop commands to shut down any active VECTR containers.

1. Copy VECTR data directory (something like /home/vectruser/oldvectrinstance/data or /opt/vectr/data) to a safe location.

1. [Install a new VECTR instance but don't start it right away](https://github.com/SecurityRiskAdvisors/VECTR/wiki/Installation#vectr-installation-instructions)

1. Move the copied VECTR data directory contents from step 2 into your new VECTR install directory 

1. Start the new VECTR instance (you may need to remove orphaned VECTR docker containers or docker networks from the previous installation)

1. Login and verify your new VECTR instance is working.  You may need to click the update button to make sure the template database and your user database is updated.

1. Archive your old VECTR instance directory.  This data is generally worth keeping in case of incident or misconfiguration.


## Manual Upgrade

Please note that for now, we can not support this upgrade path.  Any relevant documentation may be added here, but you're on your own.


## Installation Script Upgrade

**WARNING** This is still experimental and should only be used on testing VM's or portable installations.

The installer script is a riskier option to upgrade an existing VECTR installation in place.  This can only be used with VECTR instances that were previously installed with the installer scripts.  It should automatically backup your configuration data, and the migrations system will automatically backup any databases being upgraded, but there's some more risk that it will leave your VECTR installation in a state that is difficult to recover.  
1. Make sure you have the latest installer scripts! Clone them from the VECTR repo.

1. Run the installer with the -h flag to view help and understand options

1. Run the installer with the -e flag and specify your existing .env file

1. If step 2 doesn't automatically work and download the latest VECTR release, download the release zip file and specify both the -e flag with your .env file and the -r flag with the location of the downloaded latest release zip file.  The installer should prompt you for any additional information it needs to upgrade.

## Minor Version Upgrade

### 5.1.3 to 5.1.4

The new Mitre Tactic "Impact" and the heatmap have been updated in version 5.1.4. Note, this is a maintenance release, so this does not require a complex upgrade process if upgrading from 5.1.3.  
* copy wars in the release package into your existing <VECTR_DEPLOY_DIR>/wars directory. 
* copy the sra-vectr-root.zip/config/datasets.mitre-cti.json to <VECTR_DEPLOY_DIR>/config/datasets/ 