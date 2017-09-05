# Here I will be dropping some randoms docker commands and cool stufs regarding docker
 To run docker with a specific name and port
```
[root@tbola451 ~]# docker run -d --name=server01 -P nginx
e40990cf09008a76645feb760cbc0c183b025ec237f37853884ebcf118d4ba50
[root@tbola451 ~]# docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                   NAMES
e40990cf0900        nginx               "nginx -g 'daemon ..."   7 minutes ago       Up 7 minutes        0.0.0.0:32768->80/tcp   server01
```
Multple ports can be bind to port 80
```
[root@tbola451 ~]# docker run -d --name=server02 -p 8080:80 nginx
9027b9b7d249eb491324595f36cb6c6a9c6cf308f9e1d876730e0cd045cc0765
[root@tbola451 ~]# docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                   NAMES
9027b9b7d249        nginx               "nginx -g 'daemon ..."   3 seconds ago       Up 3 seconds        0.0.0.0:8080->80/tcp    server02
e40990cf0900        nginx               "nginx -g 'daemon ..."   11 minutes ago      Up 11 minutes       0.0.0.0:32768->80/tcp   server01

```
