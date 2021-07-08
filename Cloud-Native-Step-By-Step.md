# PREREQUISITE

1. Python - [https://www.python.org/downloads/](https://www.python.org/downloads/)
2. Git - [https://git-scm.com/downloads](https://git-scm.com/downloads)
3. Docker - [https://docs.docker.com/get-docker/](https://docs.docker.com/get-docker/)
4. Vagrant - [https://www.vagrantup.com/downloads](https://www.vagrantup.com/downloads)
5. Virtual Box - [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)
6. Online Diagram - [https://app.diagrams.net/](https://app.diagrams.net/)

# Architecture Consideration for Cloud Native Applications

## Run 

To run this application there are 2 steps required:

1. Initialize the database by using the `python init_db.py` command. This will create or overwrite the `database.db` file that is used by the web application.
2. Run the TechTrends application by using the `python app.py` command. The application is running on port `3111` and you can access it by querying the `http://127.0.0.1:3111/` endpoint.

# Container Orchestration with Kubernetes

## Docker for Application Packaging

**Dockerfile**

To construct a Dockerfile, it is necessary to use the pre-defined instructions, such as:
```
FROM -  to set the base image
RUN - to execute a command
COPY & ADD  - to copy files from host to the container
CMD - to set the default command to execute when the container starts
EXPOSE - to expose an application port
```
Below is an example of a Dockerfile that targets to package a Python hello-world application:
```
# set the base image. Since we're running 
# a Python application a Python base image is used
FROM python:3.8
# set a key-value label for the Docker image
LABEL maintainer="Truong Bui"
# copy files from the host to the container filesystem. 
# For example, all the files in the current directory
# to the  `/app` directory in the container
COPY . /app
#  defines the working directory within the container
WORKDIR /app
# run commands within the container. 
# For example, invoke a pip command 
# to install dependencies defined in the requirements.txt file. 
RUN pip install -r requirements.txt
# provide a command to run on container start. 
# For example, start the `app.py` application.
CMD [ "python", "app.py" ]
```

**Docker Image**

A Docker image can be built from an existing Dockerfile using the docker build command. Below is the syntax for this command:
```
# build an image
# OPTIONS - optional;  define extra configuration
# PATH - required;  sets the location of the Dockefile and  any referenced files 
docker build [OPTIONS] PATH

# Where OPTIONS can be:
-t, --tag - set the name and tag of the image
-f, --file - set the name of the Dockerfile
--build-arg - set build-time variables

# Find all valid options for this command 
docker build --help
```
For example, to build the image of the Python hello-world application from the Dockerfile, the following command can be used:

```
# build an image using the Dockerfile from the current directory
docker build -t python-helloworld .

# build an image using the Dockerfile from the `lesson1/python-app` directory
docker build -t python-helloworld lesson1/python-app
```

Before distributing the Docker image to a wider audience, it is paramount to test it locally and verify if it meets the expected behavior. To create a container using an available Docker image, the docker run command is available. Below is the syntax for this command:

```
# execute an image
# OPTIONS - optional;  define extra configuration
# IMAGE -  required; provides the name of the image to be executed
# COMMAND and ARGS - optional; instruct the container to run specific commands when it starts 
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]

# Where OPTIONS can be:
-d, --detach - run in the background 
-p, --publish - expose container port to host
-it - start an interactive shell

# Find all valid options for this command 
docker run --help
```
For example, to run the Python hello-world application, using the created image, the following command can be used:

_Note: To access the application in a browser, we need to bind the Docker container port to a port on the host or local machine. In this case, 5111 is the host port that we use to access the application e.g. http://127.0.0.1:5111/. The 5000 is the container port that the application is listening to for incoming requests._

```
# run the `python-helloworld` image, in detached mode and expose it on port `5111`
docker run -d -p 5111:5000 python-helloworld
```

To retrieve the Docker container logs use the docker logs {{ CONTAINER_ID }} command. For example:

```
docker logs 95173091eb5e
```
_Example output from a Flask application_
 * Serving Flask app "app" (lazy loading)
 * Environment: production
   WARNING: This is a development server. Do not use it in a production deployment.
   Use a production WSGI server instead.
 * Debug mode: off

**Docker Registry**

To tag an existing image on the local machine, the docker tag command is available. Below is the syntax for this command:

```
# tag an image
# SOURCE_IMAGE[:TAG]  - required and the tag is optional; define the name of an image on the current machine 
# TARGET_IMAGE[:TAG] -  required and the tag is optional; define the repository, name, and version of an image
docker tag SOURCE_IMAGE[:TAG] TARGET_IMAGE[:TAG]
```

For example, to tag the Python hello-world application, to be pushed to a repository in DockerHub, the following command can be used:

```
# tag the `python-helloworld` image, to be pushed 
# in the `pixelpotato` repository, with the `python-helloworld` image name
# and version `v1.0.0`
docker tag python-helloworld pixelpotato/python-helloworld:v1.0.0
```

Once the image is tagged, the final step is to push the image to a registry. For this purpose, the docker push command can be used. Below is the syntax for this command:

```
# push an image to a registry 
# NAME[:TAG] - required and the tag is optional; name, set the image name to be pushed to the registry
docker push NAME[:TAG]
```

For example, to push the Python hello-world application to DockerHub, the following command can be used:

```
# push the `python-helloworld` application in version v1.0.0 
# to the `pixelpotato` repository in DockerHub
docker push pixelpotato/python-helloworld:v1.0.0
```

## Create Vagrant Box And Install Kubernetes with k3s

This demo is a step-by-step guide on how to create a vagrant box and install a Kubernetes cluster using k3s. To follow this demo, reference the Vagrantfile from the course repository.

A nice introduction to Vagrant can be found in this article

Before following the demo:

1. Make sure to have VirtualBox 6.1.16 or higher installed.
2. You also need to install vagrant on your machine.

Throughout the demo, the following kubectl commands are used:

```
# Inspect available vagrant boxes 
vagrant status 

# create a vagrant box using the Vagrantfile in the current directory
vagrant up

# SSH into the vagrant box
# Note: this command uses the .vagrant folder to identify the details of the vagrant box
vagrant ssh
```

## Kubernetes Resources

## Declarative Kubernetes Manifests

## Step 1 - LOGIN TO YOUR ENVIRONMENT
Login to the SaaS URL with the JFrog Platform credentials provided to you by email.

## Step 2 - ADD LOCAL DOCKER REPOSITORY
Add a local docker repository that will be used to store your custom docker image you will create in a later step.
Navigate to the Administration Module. Expand the Repositories menu and click on the Repositories menu item.
Add a new Local Repository with the Docker package type. Enter the Repository Key “docker-dev-local” and 
keep the rest of the default settings.

## Step 3 - ADD REMOTE DOCKER REPOSITORY
Add a remote repository that will be used to store needed 3rd party images from Docker Hub.
Click on the Remote tab on the Repositories page and add a new Remote Repository with the Docker package 
type. Enter the Repository Key “docker-hub-remote” and keep the rest of the default settings.

## Step 4 - ADD VIRTUAL DOCKER REPOSITORY
Add a virtual docker repository that you will use when creating your custom docker image.
Click on the Virtual tab on the Repositories page and add a new Virtual Repository with the Docker package 
type. Enter the Repository Key “docker” and add the local and remote docker repositories you created in Steps 2 
and 3. Select your local repository that you created in Step 2 as the Default Deployment Repository. Keep the 
rest of the default settings.

## Step 5 - FORK THE JFROG DOCKER EXAMPLE GITHUB REPO
Fork the JFrog Docker example repo: https://github.com/jfrog/jfrog-docker-repo-simple-example 
This repo contains a simple Dockerfile you will use to build your custom image.

## Step 6 - UPDATE THE BASE IMAGE REFERENCE
Clone your forked repository and update the FROM line of the Dockerfile to reference your virtual 
docker repository.
FROM ${SERVER_NAME}.jfrog.io/${VIRTUAL_REPO_NAME}/alpine:3.11.5
The SERVER_NAME is the first part of the URL given to you for your environment: https://-
SERVER_NAME.jfrog.io
The VIRTUAL_REPO_NAME is the name “docker” that you assigned to your virtual repository in Step 4.Step 7 - PUSH CUSTOM IMAGE TO YOUR DOCKER REPOSITORY
Log in to your virtual repository, build, tag and push your custom image with the following commands: 
$ docker login ${SERVER_NAME}.jfrog.io
$ docker build --tag ${SERVER_NAME}.jfrog.io/${VIRTUAL_REPO_NAME}/my-docker-image:latest .
$ docker push ${SERVER_NAME}.jfrog.io/${VIRTUAL_REPO_NAME}/my-docker-image:latest

## Step 8 - TAKE A SCREENSHOT
Navigate to the Application Module, expand the Artifactory menu and click the Artifacts menu item. In the Artifact 
Tree View, expand the docker, the docker-dev-local and the docker-hub-remote repositories to show your new 
artifacts. Click on your image in your docker-dev-local repository to see its details.

## Step 9 - SUBMIT YOUR CHALLENGE ENTRY
For the last step, submit your screenshot of the completed challenge to https://jfrog.co/tshirt-challenge along 
with your shipping information!

Questions? Email me directly at truongbn@gmail.com

Good luck!
The JFrog Tea