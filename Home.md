## Summary

A Jenkins plugin to run jobs inside of docker containers.

## Setup

See [Docker Installation](https://docs.docker.com/installation/) for instructions on getting docker installed on your system.

1. Add the following options to the docker service
 * `-H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock`
 * For Red Hat/CentOS, this is done in the `/etc/systconfig/docker` by setting the `other_args` variable
 * This exposes the docker API over HTTP, which is how the plugin communicates with docker
 * Port 2375 is the standard port for plain text and port 2376 is the standard port for SSL
2. Create directory `/var/lib/jenkins`
  * This is where the slave jar will be downloaded, but you can put other files there as well
  * The directory is mapped into every job container, read-only, at `/var/lib/jenkins/host`
  * When the job container starts, the slave jar is copied to `/var/lib/jenkins/home`
3. Setup `deploy/sync_agent` as a cron job to run every 10 minutes
 * Edit the script to set the correct Jenkins host
 * Run the script immediately to download the slave jar
4. Setup `deploy/cleanup_containers` as a cron job to run daily

After installing docker, read through the instructions on [[securing the docker API|Securing-Docker-API]]. Enabling encryption and authentication is highly recommended because, according to the docker docs, it is relatively trivial to gain root access to the host.