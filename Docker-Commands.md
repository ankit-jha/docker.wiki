**docker pull ubuntu** # Pull the latest ubuntu image from a docker registry

**docker image ls** # List images ([Docs](https://docs.docker.com/engine/reference/commandline/image_ls/))

**docker image rm b2cc18a9f62f** #Remove docker image with id b2cc18a9f62f

**docker rmi $(docker images -q)** #Remove all images

**docker start 9aa4d10488e0** # Start a container with id 9aa4d10488e0

**docker stop 9aa4d10488e0** # Stops a running container with id 9aa4d10488e0

**docker stop $(docker ps -a -q)** #Stop all containers

**docker export 9aa4d10488e0** # Export is used to persist a container (not an image)

**docker save myApp-v1** # Save is used to persist an image
[Difference b/w docker save and docker export](https://tuhrig.de/difference-between-save-and-export-in-docker/)

**docker system prune** #Removes all stopped containers, all dangling images and all unused networks

**docker system df** #Provide summary about different docker objects

**docker exec 9aa4d10488e0 ls** # Run a command in a running container with id 9aa4d10488e0

**docker exec -it apache bash** #Log in bash shell of the container named apache

**docker exec apache ls** #Run ls command in bash shell of the container apache and display output

**docker exec apache sh -c "echo 1 & echo 2"** #Run any command in bash shell of the container apache and display output

**docker ps** # Shows all running containers (ps Process Status)

**docker ps -a** # Shows all containers

**docker ps -f "name=apache"** #Show container named apache

**docker ps --format '{{.Names}}'** #List only container names

**docker rm -f $(docker ps -a -q)** #Remove all containers (active and stopped)

**docker run -it --rm r-base /usr/bin/bash** #Remove the stopped containers (--rm) and run new r-base container in interactive mode

**docker rm 9aa4d10488e0** # Remove the container with id 9aa4d10488e0([Docs](https://docs.docker.com/engine/reference/commandline/rm/))

**docker rm $(docker stop $(docker ps -a -q -f ancestor=continuumio/anaconda3))** #Remove container by image name continuumio/anaconda3

**docker rm $(docker ps -a | grep "flask run" | awk '{ print $1 }')** #Remove container by pattern "flask run"

**docker volume ls** #Show all docker volumes ([Docs](https://docs.docker.com/storage/volumes/#create-and-manage-volumes))

**docker logs <container_id>**

**docker logs <container_id> --follow** #Continue streaming the new output from the container

**docker logs <container_id> --timestamps** #Add timestamps to logs

**docker logs --follow --tail 10 container_name** #Stream container logs from last 10 lines

**docker inspect <container_id>/<image_id>** #Inspect detail information about docker objects

**docker container rename dev test** #Rename container from dev to test

**docker container rename 9aa4d10488e0 dev** #Rename container with id 9aa4d10488e0 to dev

**docker container prune** #Remove all old stopped or exited containers

**docker cp apache:/logs/messages.log ~/Downloads** #Copy logs from container named apache to host directory 

**docker cp ~/Downloads/messages.log apache:/home/logs/messagescopy.log** #Copy logs from host to apache container 

**CTRL-p CTRL-q** # Exit a container and leave it running

# Build Commands

**docker build -t apiserver .** #Build docker image with name apiserver using `.` local context ([Docs](https://docs.docker.com/engine/reference/commandline/build/))
