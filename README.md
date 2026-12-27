Learn Docker in AWS Linux VM
===============================

- Go to AWS and create an EC2 and make sure to create a keypair.
- Go to connect in the ec2 and follow the 2 commands one to give permission to your keyfile and other for logging in.
<br>
=========================================================================
<br>
Do the followings after logging in Linux machine through your terminal:
<br>
=========================================================================
<br>
<br>

- Very first command must type: sudo apt update. This updates your linux machine to latest.
- sudo apt install docker.io = This installs docker into your machine. 

<br>
How docker works? <br>

- Dockerfile is first step its a blueprint tells you what you need. For example this file will contain how to build or what application it is. It will list everything it needs to build image.

- Docker image is produced from the Dockerfile. This image can be used as much you want. It's like a model of what it is. It's a reusable thing. For example, Dockerfile is a instruction manual or piece of paper how to make a house. Docker image is the model which is drawn from that piece of paper. This model can be used to produce many houses.

- Docker container is the product which comes from the docker image. This means, docker container is the house.
