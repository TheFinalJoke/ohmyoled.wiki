# Docker, Preferred! 
The production docker container is on Docker Hub! 

## SetUp
1. Install Docker
> * To install Docker on your Raspberry pi. 
> * Follow instructions [here](https://docs.docker.com/engine/install/debian/)
2. Build the configuration, Go to the configuration part of the wiki
3. Set your timezone, so the Time is correct
* I set mine in Central, US 
* `sudo timedatectl set-timezone America/Chicago` 
3. Run Docker Container 
* `sudo docker run -v /etc/ohmyoled:/etc/ohmyoled/ -v /etc/localtime:/etc/localtime --privileged -d thefinaljoke/ohmyoled:latest`
* Lets Break this down, 
* -v /etc/ohmyoled:/etc/ohmyoled
> This is to pass your configuration to the container. 
> Requirement: the mount point inside of the container is /etc/ohmyoled 
* -v /etc/localtime:/etc/localtime
> Sets your timezone inside of your container
* --priviledged 
> Allows your container to access your GPIO Pins to display to the OLED Matrix
* -d 
> Detach the container from the terminal (run in the background) 