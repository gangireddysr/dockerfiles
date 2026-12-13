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