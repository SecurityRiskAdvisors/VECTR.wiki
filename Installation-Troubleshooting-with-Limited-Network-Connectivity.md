# VECTR Installation - Limited Network Connectivity

Use the following instructions to install VECTR in an environment with limited networking connectivity.

This includes environments such as:
* Internal DNS used that blocks, proxies, or doesn't forward connections to Ubuntu/Debian APT repos
* Heavily proxied corporate environements with non-standard forwarding
* Lab environments with no external connectivity

## What to do after a failed installation

### Delete broken VECTR Docker images created by the docker-compose command

First, find out the image IDs for vectr_tomcat, tomcat, and mongo.

```shell
sudo docker image ls
```

This should give you a response like:
```shell
REPOSITORY                                  TAG                 IMAGE ID            CREATED             SIZE
vectr_tomcat                                <none>              ea0d2c56aa51        2 weeks ago         463MB
mongo                                       latest              be794d32724f        2 weeks ago         463MB
tomcat                                      <none>              faeba83c9bc7        2 weeks ago         463MB
<none>                                      <none>              b481d4629715        2 weeks ago         463MB
```

If you aren't hosting any other services on this host, you can delete all of the images.  Otherwise, let's just get rid of vectr_tomcat, mongo, and tomcat if they exist.

Use the IMAGE ID from the command you ran previously to remove the image.
```shell
sudo docker rmi <IMAGE_ID>
```

**Warning:** You may encounter an error if there's a container using this image.  You'll need to stop and/or delete the container before proceeding.
```shell
Error response from daemon: conflict: unable to delete faeba83c9bc7 (must be forced) - image is being used by stopped container f362fd3b5291 (CONTAINER_ID)
```

If you encounter this error, run the following commands: (**Note**: The CONTAINER_ID is the last ID in the above message, f362fd3b5291 and NOT the faeba83c9bc7 ID which is the image ID.)
```shell
sudo docker stop <CONTAINER_ID>
sudo docker rm <CONTAINER_ID>
```
Then delete the images (run this command and the preceeding steps for all VECTR-related containers like tomcat, mongo, vectr_tomcat in the above list.
```shell
sudo docker rmi faeba83c9bc7
```

### Load in pre-built VECTR docker images

Download our Tomcat image to your server (Despite the version being older, these docker images work fine with the latest version of VECTR since the Docker image hasn't changed since 5.2.5):
	
<https://github.com/SecurityRiskAdvisors/VECTR/releases/download/ce-5.2.5/tomcat.tgz>
	
	
Download the MongoDB image server:
		
<https://github.com/SecurityRiskAdvisors/VECTR/releases/download/ce-5.2.5/mongo.tgz>
	
	
Install the tomcat image:
		
```shell
sudo docker load -i tomcat.tgz
```
	
Install the mongodb image:
	
```shell		
sudo docker load -i mongo.tgz
```

Now you can run the docker-compose command printed at the end of the installer.


## Installing from scratch - No prior installation attempts

Follow instructions at [Load in pre-built VECTR docker images] above.  Then run the VECTR installer script and follow the instructions at the end.  With limited connectivity it's recommended to run the installer with the -r flag to use an existing downloaded copy of the release bundle.

For example, if you have the shell scripts and the release bundle all downloaded to the current working directory you would run:
```shell
sudo ./vectr-install.sh -r sra-vectr-runtime-5.3.1-ce.zip
```