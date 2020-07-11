# pm

## pm setup
Interactive setup, you only need to run this once. 

## pm service
### pm service build
build one or more services, take service names as argument, leave empty to build all.

example:
```shell
pm service build # build all services
pm service build web # build all containers in web
```

### pm service logs
Get the logs for a specific service
you can use -f to follow the output

example:
```shell
pm service logs #  Get the logs from all services
pm service logs -f web # follow the logs from the web service
```
### pm service ls
return the list of all services

example:
```shell
pm service ls
```

### pm service restart
restart one or more services, take service names as argument, leave empty to restart all.
you can use -t to specify a timeout.

example:
```shell
pm service restart -t 0 # restart all services instantly
pm service restart web # only restart web 
```

### pm service start
start one or more services, take service names as argument, leave empty to start all.

example:
```shell
pm service start # start all services
pm service start web # only start web 
```
### pm service stop
stop one or more services, take service names as argument, leave empty to stop all.
you can use -t to specify a timeout.

example:
```shell
pm service stop -t 0 # stop all services instantly
pm service stop web # only stop web 
```

## pm container

### pm container build
build one or more container, take containers names as argument, leave empty to build all.

example:
```shell
pm container build # build all containers
pm container build web-nginx # build only nginx
```
### pm container exec
run a command inside a container, similar to docker exec.
Use -- if to avoid parameters confusion.

example:
```shell
pm container exec web-nginx # run bash by default
pm container exec web-nginx -- ls -l
```

### pm container logs
Get the logs for a specific container
you can use -f to follow the ouput

example:
```shell
pm container logs #  Get the logs from all containers
pm container logs -f web-nginx # follow the logs from nginx
```
### pm container ls
return the list of containers

example:
```shell
pm container ls
```

### pm container restart
restart one or more container, take containers names as argument, leave empty to restart all.
you can use -t to specify a timeout.

example:
```shell
pm container restart -t 0 # restart all containers instantly
pm container restart web-nginx # only restart nginx 
```

### pm container start
start one or more container, take containers names as argument, leave empty to start all.

example:
```shell
pm container start # start all containers
pm container start web-nginx # only start nginx 
```
### pm container stop
stop one or more container, take containers names as argument, leave empty to stop all.
you can use -t to specify a timeout.

example:
```shell
pm container stop -t 0 # stop all containers instantly
pm container stop web-nginx # only stop nginx 
```


## pm dns

### pm dns ls
List all entries in your DNS server.

example:
```shell
pm dns ls 
```
### pm dns add
Add a new entry to your DNS server
It take a zone, a name, a type, and a record as arguments.
You can also specify a ttl with --ttl 

example:
```shell
pm dns add example.com. local.example.com. A 127.0.0.1 # Make local.example.com point to 127.0.0.1
```
### pm dns rm
Remove an entry from your DNS server
It take a zone, a name, a type as arguments.

example:
```shell
pm dns rm example.com. local.example.com. A # Remove local.example.com from the DNS
```


### pm dns rebind
rebind is a wrapper around add to help create rebinding domain.
It take a zone, a name and a list of ips as argument.
It will create a zone with a ttl of 0 that will reply with a random ip from the list.
 

example:
```shell
pm dns rebind example.com. rebind.example.com. 127.0.0.1 42.42.42.42 169.254.169.254 # rebind.example.com will return one of those ip randomly
```
## pm volume
### pm volume ls
list all named volumes.

example:
```
pm volume ls
```
### pm volume mount
(require sshfs)
mount the remote volume locally in a temporary folder and start a shell inside, once the shell is closed the volume is unmounted.
You can also specify the mountpoint folder.

example:
```shell
pm volume mount webroot # mount webroot in a tmp folder
pm volume mount webroot ./remote # mount webroot in ./remote
``` 


example:
```
pm volume backup webroot # create a backup of the webroot
```

### pm volume backup
take a volume name as argument.
will create backup of the volume on your server host

example:
```
pm volume backup webroot # create a backup of the webroot
```

## pm ps
Similar to docker ps

example:
```shell
pm ps
```

## pm ssh

will ssh you to your host server. wrapper around docker-machine ssh

example:
```shell
pm ssh
```


## pm env
will show the env variable needed to connect to your docker-machine. wrapper around docker-machine env
You can use this to control the pwning machine on docker level

example:
```shell
eval $(pm env) # all following docker command will use your remote host
docker ps
```