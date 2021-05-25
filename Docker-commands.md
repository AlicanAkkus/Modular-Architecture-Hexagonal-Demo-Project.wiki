**1. Stop and remove all running docker containers**

```
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
```