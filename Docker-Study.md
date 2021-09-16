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

```
---
