# Windows
## Prerequisites
* [VitrualBox 4.3.28](http://download.virtualbox.org/virtualbox/4.3.28/VirtualBox-4.3.28-100309-Win.exe)
* [Git](https://github.com/msysgit/msysgit/releases/download/Git-1.9.5-preview20150319/Git-1.9.5-preview20150319.exe)
* The sources of the WAS project that has to be Samba shared

## Installation guide
1. Open Git Bash
2. `cd <path_to_working_directory>\\docker-build\\windows` (You need to escape the "\")
3. `01_install.sh` (Install Docker & Docker-machine)
4. `02_create_vm.sh`
5. `03_share_folder.sh` (Requires IP address of the created VM)
6. `04_start_vm.sh <VM_name>`

You're all set ! Now let's build and run the was-container.

## Build & Run the Container
Still in Git Bash, build the container by running this command:

`docker build -t was-container <path_to_working_dir>\\docker-build\\`

This will execute all the commands written in the Dockerfile located in the folder <path_to_working_dir>\docker-build\

Now that your container is created, run an image of it:

`docker run -v //mnt/share:/where-artists-share -i -t was-container`

This will create an image of the was-container and map the /mnt/share folder located on your VM, to your docker image and log you into it. Remember that your /mnt/share is a mount of your Samba shared folder where you sources should be, meaning that your sources are available on your docker image at /where-artists-share. 

# Ubuntu 14.04
## Install docker

From [Docker Documentation](http://docs.docker.com/linux/started/):

>Log into your Ubuntu installation as a user with sudo privileges.

>Verify that you have wget installed.

>`which wget`

>If wget isn’t installed, install it after updating your manager:

> `sudo apt-get update` 

> `sudo apt-get install wget`

> Get the latest Docker package.

> `wget -qO- https://get.docker.com/ | sh`

> The system prompts you for your sudo password. Then, it downloads and installs Docker and its dependencies.

> Note: If your company is behind a filtering proxy, you may find that the >apt-key >command fails for the Docker repo during installation. To work around this, add the key directly using the following:

> `wget -qO- https://get.docker.com/gpg | sudo apt-key add -`

> Verify docker is installed correctly.

> `sudo docker run hello-world`

> This command downloads a test image and runs it in a container.

To avoid the need of sudo for further docker commands:

`sudo usermod -aG docker <your_user>` (You might need to log out and log in to make it work)

## Install Docker Compose
### Prerequisite
You need the rights to write to the /usr/local/bin to complete the install:

`sudo chown -R <your_user> /usr/local/bin`

`sudo chmod -R 755 /usr/local/bin`

### Installation
To install Docker Compose, all you have to do is exec the following commands:

    curl -L https://github.com/docker/compose/releases/download/1.3.1/docker-compose-`uname -s`-`uname -m` > /usr/local/bin/docker-compose
    chmod +x /usr/local/bin/docker-compose

## Build & Run the Container
Build & Run the Container by running these commands:

`cd <path_working_dir>`

`docker-compose build`

`docker-compose up -d`

If everything is OK, this command should return a result like this:

> Creating whereartistsshare_web_1...

To know the IP Address of this new image:

`docker inspect $(docker ps -q) | grep IPA`

You can now access to your WAS project by connecting to:

`http://<image_IP_adress>:8000`

# Usefull Docker commands
* [attach](https://docs.docker.com/reference/commandline/attach/)
* [build](https://docs.docker.com/reference/commandline/build/)
* [kill](https://docs.docker.com/reference/commandline/kill/)
* [port](https://docs.docker.com/reference/commandline/port/)
* [pull](https://docs.docker.com/reference/commandline/pull/)
* [restart](https://docs.docker.com/reference/commandline/restart/)
* [rm](https://docs.docker.com/reference/commandline/rm/)
* [run](https://docs.docker.com/reference/commandline/run/)
* [start](https://docs.docker.com/reference/commandline/start/)
* [stop](https://docs.docker.com/reference/commandline/stop/)
* Remove all the containers: `docker rm $(docker ps -a -q)`
* Get IP Address of the newly created image: `docker inspect $(docker ps -q) | grep IPA`