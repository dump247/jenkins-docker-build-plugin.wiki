# Requirements

The only thing that must be installed on a build agent is Java 6+. This is required to run the Jenkins agent jar. Java must be included in the system path or JDK_HOME/JAVA_HOME environment variables set.

A specific job may need other things installed, such as git, to execute the build.

# Create an Image

The easy way to create an image is to start a container with `bash` and directly install things you need. This can be a good way to test things out, but it is not a sustainable solution. Docker supports a file format for describing the image that you want. This descriptor can be checked into source control and makes for a repeatable structure.

The examples use `dockerfile/java:openjdk-7-jdk` as a base image, but any image will do. The example image is based on ubuntu.

## Direct Install

Start a container running bash in interactive mode.

`docker run -t -i dockerfile/java:openjdk-7-jdk /bin/bash`

At this point, you simply install what you need and exit when done:

```bash
[ root@ce14f36e270a:/data ]$ apt-get update
[ root@ce14f36e270a:/data ]$ apt-get install redis-server
[ root@ce14f36e270a:/data ]$ exit
```

You now have a container that an image can be created from. You can, optionally, provide an author and commit message. The REPOSITORY value depends on where you are storing the image. This will be described later.

```bash
CONTAINER_ID=$(docker ps -l -q) # Get the ID of the most recent container
docker commit                                            \
    --author "John Hannibal Smith <hannibal@a-team.com>" \
    --message "Commit message"                           \
    ${CONTAINER_ID}                                      \
    REPOSITORY
```

Once committed, the image can be pushed to the registry.

## Dockerfile

For information on the structure and usage, see the [dockerfile documentation](https://docs.docker.com/reference/builder).

> Docker can build images automatically by reading the instructions from a Dockerfile. A Dockerfile is a text document that contains all the commands you would normally execute manually in order to build a Docker image. By calling docker build from your terminal, you can have Docker build your image step by step, executing the instructions successively.

Create a file named Dockerfile

```
FROM dockerfile/java:openjdk-7-jdk

MAINTAINER John Hannibal Smith <hannibal@a-team.com>

RUN apt-get update
RUN apt-get install -y redis-server
```

Create an image from the Dockerfile. Run the build command in the same directory that contains the Dockerfile.

```bash
docker build --tag=REPOSITORY .
```

The REPOSITORY value depends on where you are storing the image. This will be described later.