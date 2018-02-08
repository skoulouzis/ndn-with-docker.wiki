This is a simple test of the NFD. 

On the hosting node start NFD A:
```bash
sudo docker run --name nfd-A nfd
```
On the hosting node start NFD B:
```bash
sudo docker run --name nfd-B nfd
```
Get IP addresses of nfd-A. On the hosting node type:
```bash
sudo docker inspect nfd-A | grep IPAddress
```
Get IP addresses of nfd-B. On the hosting node type:
```bash
sudo docker inspect nfd-B | grep IPAddress
```

Log in nfd-A. On the hosting node type:
```bash
sudo docker exec -it nfd-A bash
```
Log in nfd-B. On the hosting node type:
```bash
sudo docker exec -it nfd-B bash
```

Add to nfd-A a route to nfd-B. On nfd-A type:
```bash
nfdc face create udp://$nfd-B_IP
```
The output should look like this:
```bash
face-created id=260 local=udp4://172.17.0.2:6363 remote=udp4://172.17.0.3:6363 persistency=persistent reliability=off
```

On nfd-A type:
```bash
nfdc route add /example udp://$nfd-B_IP
```
The output should look like this:
```bash
route-add-accepted prefix=/example nexthop=260 origin=static cost=0 flags=child-inherit expires=never
```


Send message from nfd-B to nfd-A. On nfd-B type:
```bash
/ndn-cxx/build/examples/producer
```

On nfd-A type:
```bash
/ndn-cxx/build/examples/consumer
```
The output should look like this:
```bash
Sending /example/testApp/randomData?ndn.MustBeFresh=1&ndn.InterestLifetime=2000
Name: /example/testApp/randomData/testApp/%FD%00%00%01at%F9Y%5B
MetaInfo: ContentType: 0, FreshnessPeriod: 10000 milliseconds
Content: (size: 11)
Signature: (type: SignatureSha256WithRsa, value_length: 256)
```

If no data are send from nfd-B you should see something like this
```bash
Sending /example/testApp/randomData?ndn.MustBeFresh=1&ndn.InterestLifetime=2000
received Nack with reason NoRoute for interest /example/testApp/randomData?ndn.MustBeFresh=1&ndn.InterestLifetime=2000&ndn.Nonce=2055367689
```