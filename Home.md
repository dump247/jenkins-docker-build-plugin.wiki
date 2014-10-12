## Summary

A Jenkins plugin to run jobs inside of docker containers.

## Setup Slave Host

See [Docker Installation](https://docs.docker.com/installation/) for instructions on getting docker installed on your system.

The plugin communicates with the docker daemon over HTTP. To expose the API, pass the following arguments to the docker daemon: `-H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock`. Port 2375 is the standard port for plain text and port 2376 is the standard port for SSL.

After installing docker, read through the instructions on [[securing the docker API|Securing-Docker-API]]. Enabling encryption and authentication is highly recommended.