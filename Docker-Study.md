02.도커 엔진
---
```
#docker -v

#docker run -i -t --name myubuntu ubuntu:18.04

#docker pull centos:7

#docker images

#docker create -i -t --name mycentos centos:7

#docker start mycentos

#docker attach mycentos

#docker ps -a

#docker inspect | grep Id

#docker run -i -t ubuntu:18.04 echo hello world!

#docker stop myubuntu

#docker rm myubuntu

#docker rm -f mycentos

#docker container prune

#docker rename myubuntu mylinux

#docker ps -a -q

#docker stop $(docker ps -a -q)

#docker rm $(docker ps -a -q)

#docker run -i -t --name myubuntu -p 80:80 ubuntu:18.04

#docker run -d --name wordpressdb -e MYSQL_ROOT_PASSWORD=password -e MYSQL_DATABASE=wordpress -v /home/jaehyunlee/mywordpress_db:/var/lib/mysql mysql:5.7


#docker run -d -e WORDPRESS_DB_HOST=mysql -e WORDPRESS_DB_USER=root -e WORDPRESS_DB_PASSWORD=password --name wordpress --link wordpressdb:mysql -p 80 wordpress

#docker exec -i -t wordpressdb /bin/bash

#docker volume create --name myvolume

#docker volume ls

#docker inspect --type volume myvolume

#docker run -i -t --name volume_auto -v /root ubuntu:14.04

#docker container inspect volume_auto

#docker volume prune

#docker network ls

#docker network inspect bridge

#docker network create --driver bridge --subnet=172.72.0.0/16 --ip-range=172.72.0.0/24 --gateway=172.72.0.1 mybridge

#docker run -i -t --name mynetwork_container --net mybridge ubuntu:20.04

#docker network connect mybridge mynetwork_container

#docker run -i -t --name network_host --net host ubuntu:20.04

#docker run -i -t -d --name network_container_2 --net container:network_container_1





#docker commit -a "phyljh" -m "my first commit" commit_test commit_test:first

#docker save -o ubuntu_20_04.tar ubuntu:20.04

#docker load -i ubuntu_20_04.tar



```
---
