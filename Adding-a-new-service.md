Let's create a new service, in this example I will add [the lounge](https://thelounge.chat/) to pwn-machine, it's a nice IRC client with web UI.

First we need to create a new folder for our service. 
```shell
mkdir $PM_PATH/services/irc
```

In this folder you need to write a docker-compose.yml file that describe your service.


```yaml
# $PM_PATH/services/irc/docker-compose.yml
version: "3.7"
services:
  irc:
    image: "thelounge/thelounge" # official image
    networks:
      - traefik                  # connected to the traefik network
    volumes:
      - irc:/var/opt/thelounge 
    labels:
      - "pm.http.port=9000"      # tell traefik which port is listening for http connection 

volumes:
  irc:
    name: irc                    # named volume so we can use it in the command line tool
```

Now we need to edit pm configuration file $PM_PATH/config.yml
In the services section you need to add a new entry describing your service. 

```yaml
# $PM_PATH/config.yml

...

services:
  irc: # service name
    compose-file: '/path/to/docker-compose.yml' # optional, default to $PM_PATH/services/$SERVICE_NAME/docker-compose.yml
    https: # optional, expose the service via https 
      domains: # required, list of domain that will be forwarded to the service.
        irc.example.com:  # You can use * for wildcard domain
          ip-allow-list:  # optional, restrict access based on ip or range
          - 42.42.43.43
          - 42.42.42.42/24
          basic-auth:
          - "test:$$apr1$$H6uskkkW$$IgXLP6ewTrSuBkTrqE8wj/" # protect domain with basicAuth
          - "~test:test"  # if the line start with ~, pm will hash the password for you
    http: # optional, expose the service via http
      domains:
        - unsafe-irc.example.com
       
```

Everything is ready, you can now start your new service.

```shell
pm service start irc
```

