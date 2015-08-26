# Docker
Docker is the fastest way to try out Sleepy Puppy.  This is for **Play** only, as TLS is not configured for this setup which will prevent Sleepy Puppy for loading captures on TLS enabled sites.  For more detailed instructions about the Docker setup, go [here](https://github.com/Netflix/sleepy-puppy-docker)

## Requirements
* Latest version of [Docker Toolbox](https://www.docker.com/toolbox)
* Running boot2docker vm
* Terminal with all docker env variables set

Clone the Docker files and launch
>git clone https://github.com/Netflix/sleepy-puppy-docker

Run Docker compose
>cd sleepy-puppy-docker && docker-compose-up

Determine boot2docker ip
>boot2docker ip

Once you have the ip address for boot2docker you can log into Sleepy Puppy with:

```
http://<ip address>
user: admin
pass: password
```

