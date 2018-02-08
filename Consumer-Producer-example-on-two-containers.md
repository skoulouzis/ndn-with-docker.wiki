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

Add to nfd-A a route to nfd-B. On nfd-A type:
```
nfdc face create udp://$nfd-B_IP
```
The output should look like this:
```
face-created id=260 local=udp4://172.17.0.2:6363 remote=udp4://172.17.0.3:6363 persistency=persistent reliability=off
```

On nfd-A type:
```
nfdc route add /example udp://$nfd-B_IP
```
The output should look like this:
```bash
route-add-accepted prefix=/example nexthop=260 origin=static cost=0 flags=child-inherit expires=never
```