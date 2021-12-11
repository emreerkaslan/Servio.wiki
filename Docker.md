Docker is a highly popular tool to deploy applications. It is so common now that it is a norm now.

Ultimate concept that is compared with Docker is Virtual Machines because Docker typically provides a standardized environment to keep and run various applications.

# Definitions

Docker Image: is basically an immutable copy or snapshot of a mix of source code, libraries and dependencies. Docker images can be multiple and of many types. Images can't be changed later once they are pushed to Docker Hub.

Docker Hub: is the online platform of Docker where images can be kept. Images can be public or private meaning that users can search, find or use public images of other users with little to no modification required. 

Docker Container: is a runtime environment built based on specific Docker images. Docker containers run on the specific image provided and they can be multiple just like images. Typically multiple images and containers are present for a whole functioning application and it is a good practice to create a single Docker image for each service that is required for the application, like APIs, databases, SDKs etc. Docker containers provide a writable layer on top of image so that each time it is modified layer is added and a new image is created with the modifications. Containers can not exist without images but vice versa is possible. Containers can be running, stopped, restarted.

Dockerfile: is a script that defines how to build a particular Docker image and it acts as an interface for single users or clients to communicate with Docker system.

# Advantages

Docker provide many advantages so that it is preferred by developers and system admins for various use reasons. Docker mantra is "build once, run anywhere."

1. Docker provides standardization of running environment. Applications run the same way everywhere. It is a big advantage development and it could be both downside or upside for testing. Developers need a stable and standardized environment to build features. Local machines cause a bazillion problems during development. Those problems may be due to IDE, inefficiencies in local machine, inadequacies in local machine, problems in emulators etc. On the other hand, specific testing scripts may require multiple environments for application features to be tested. Docker can be used to produce those environments for testing as well.

1. Docker makes sharing and deploying applications easy. It is easy to use Docker and it provides an environment to share image with anybody else. Other people can just get access to shared images and run on their own. Users can benefit from a huge ecosystem of public images as well.

1. Docker is high speed and highly scalable. It utilizes a technology that abstracts user space in contrast to virtual machines which abstract the operating system from the hardware. Thanks to this technology, Docker containers are lightweight. Ability to build multiple high speed containers that can work with each other provides users to scale their applications easily. Containers have a modular structure. For example, your web app utilizes a Postgres container and for some reason you need a Redis database. All that is required is to create a container based on a Redis image and connect with other containers. Ta Da! It works seamlessly.

# Docker Operations

1. Creating a Dockerfile 

(Dockerfile for Java Program e.g.)

 #base image
 FROM openjdk:8
 COPY ./src/java
 WORKDIR /src/java
 RUN ["javac","JavaExample.java"]
 ENTRYPOINT ["java","JavaExample.java"]

1. Creating a Docker Image:
docker build -t [repository name]:[tag]

1. Listing Docker Images
docker images

1. Creating a Docker Container
docker run [image ID]

1. Monitor Container Details
docker ps -a

1. Monitor Running Container Details
docker ps -q