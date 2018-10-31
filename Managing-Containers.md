The following commands assist you in managing containers:
```
docker ps    # list running containers
docker ps -a    # list all containers (including stopped)
docker images    # list images available on-system
docker rm b98a2365e498    # remove docker container with ID
docker rmi b98a2365e498    # remove docker image with ID
docker restart 5b98a2365e498     # restart docker container
```

Naturally, you can build compound statements which offer more power
```
docker rm $(docker ps -a -q)    # clear stopped containers
docker rmi $(docker images | grep "^<none>" | awk '{print $3}') # clear untagged images
```