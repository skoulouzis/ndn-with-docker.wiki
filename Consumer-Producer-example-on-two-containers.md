This is a simple test of the NFD. 

On the hosting node start NFD A:
```
sudo docker run --name nfd-A nfd
```
On the hosting node start NFD B:
```
sudo docker run --name nfd-B nfd
```
Get IP addresses of nfd-A. On the hosting node type:
```
sudo docker inspect nfd-A | grep IPAddress
```
Get IP addresses of nfd-B. On the hosting node type:
```
sudo docker inspect nfd-B | grep IPAddress
```

Log in nfd-A. On the hosting node type:
```
sudo docker exec -it nfd-A bash
```
Log in nfd-B. On the hosting node type:
```
sudo docker exec -it nfd-B bash
```

Add a route to an NFD host
