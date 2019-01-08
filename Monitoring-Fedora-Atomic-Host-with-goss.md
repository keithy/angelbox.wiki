The container telephoneorg/dcgoss:latest appears to have everything we need in it.
```
docker run -ti --name goss -v /:/host --net=HOST telephoneorg/dcgoss cp 
```
