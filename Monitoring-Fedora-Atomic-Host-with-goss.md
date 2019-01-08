The container telephoneorg/dcgoss:latest appears to have everything we need in it.
```
docker run -ti --name goss -v /:/host --net=HOST telephoneorg/dcgoss cp 
docker run -it --name goss --privileged --ipc=host --net=host --pid=host -e HOST=/host -e NAME=goss -e IMAGE=telephoneorg/dcgoss -v /run:/run -v /var/log:/var/log -v /etc/localtime:/etc/localtime -v /:/host telephoneorg/dcgoss bash
```
