# Setup Dev Environment

## Install Docker
* Linux
***

[http://docs.docker.com/linux/started/](http://docs.docker.com/linux/started/)
* Mac OS X
***

[http://docs.docker.com/mac/started/](http://docs.docker.com/mac/started/)
* Windows
***

[http://docs.docker.com/windows/started/](http://docs.docker.com/windows/started/)

## Install [Docker Machine](https://docs.docker.com/machine/)
Docker Machine lets you create Docker hosts on your computer, on cloud providers, and inside your own data center. It creates servers, installs Docker on them, then configures the Docker client to talk to them.

* Linux & Max OS X
***

̀`curl -L https://github.com/docker/machine/releases/download/v0.3.0/docker-machine_darwin-amd64 > /usr/bin/docker-machine
chmod +x /usr/bin/docker-machine`
* Windows
***

See the following link for detailed informations: 
***

[https://docs.docker.com/machine/](https://docs.docker.com/machine/)

## Create local VM
You need to create a local VM that will host your Docker container. To do so, execute the following command:
***

`docker-machine create --driver virtualbox <VM_name>`
***

Now, you have to tell Docker to communicate with that VM using:
`eval "$(docker-machine env dev)"`

## Clone Repository
If you have already cloned the repo, go to the next chapter. If not, run these commands:
***

`cd <path_to_working_dir>
git clone https://github.com/KeserOner/where-artists-share`
***

You can now go on to the next chapter :)

## Build & Run the Container
Build the Container by running this command:
***

`docker build -t was-container <path_to_working_dir>\docker-build\`
***

This will execute all the commands written in the Dockerfile located in the folder.
Now that your container is created, run an image of it:
***

`docker run -i -t was-container`
