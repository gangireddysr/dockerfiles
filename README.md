# dockerfiles

# FROM 
Reference to Base OS of the image. First Instruction should be FROM 
Provided Almalinux install command with RHEL equal version


# RUN
Run Instruction is used to configure the images like installing Packages, Configurations, Creations
Provided and FROM Command 
Provided RUN Command to install nginx

It will capture the Base OS from "FROM" command and install the nginx using "RUN" Command



# CMD

Referring the Base Image
Configuring using RUN instruction 
Running the container 

Instruction inside CMD should run the container for infinite time. Command we are giving inside CMD should run in foreground, then we should take it into background.


# LABLES

Adds the metadata to the images, used for filters.

# EXPOSE

Ports information

# COPY
Copy files from workspace to image

Command to build the image
docker build -t URL/username/image-name:version .
docker build -t gangireddysr/from:v1 .

docker tag image-name:version username/image-name:version
docker push -> push the image to cnetral repo

# Env
env key = value -> maintaining env URL's 

# ADD

ADD is also like COPY to copy the content inside the image. But ADD has 2 extra capabilities

1. It can directly fetch the content from internet
2. It can directly untar the file inside container/image


# CMD ENTRYPOINT

1. CMD instruction can be overriden.
2. ENTRYPOINT can't be overriden, if we try it will go and append that leads to failure
3. CMD can be used to supply the default args to ENTRYPOINT. You can always override the default args at run time

# ARG

ARG can be the first instruction in an exceptional case i.e to supply the version to the base image.. after FROM instruction we can't access ARG variable

# ARG vs ENV

1. ENV is used to supply the key value pairs for the container/runtime
2. ARG is used to supply the values to variables at build time.
3. ARG can't be accessible inside container.


# USER

Default user to run the container

# WORKDIR 

Working directory for the container/image

# ONBUILD

Force the users to follow ONBUILD instructions while using some image