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
- sudo apt install tree = it installs tree which lets you see the files or folder structures better.

<br>
How docker works? <br>

- Dockerfile is first step its a blueprint tells you what you need. For example this file will contain how to build or what application it is. It will list everything it needs to build image.

- Docker image is produced from the Dockerfile. This image can be used as much you want. It's like a model of what it is. It's a reusable thing. For example, Dockerfile is a instruction manual or piece of paper how to make a house. Docker image is the model which is drawn from that piece of paper. This model can be used to produce many houses.

- Docker container is the product which comes from the docker image. This means, docker container is the house.
<br>

Lets Start with Docker Now:
<br>

- docker --version = it will show the docker version. If it does you have successfully installed docker.
- docker images = it will throw and error you need to set permission to docker because you haven't given any permission yet.
- cat /etc/group = You will see docker has no permission to the user. (You will see this: docker:x:109:)
- type in whoami = it will give you the username
- sudo usermod -aG docker $USER = it will give permission to the current user
- Now type in again cat/etc/group you will see user got added for permission.
- sudo reboot = the VM will restart and your applied permissions will be set. You will have to log back in again.
- docker images= now you should not see anymore errors.

<br>

- mkdir Web = creates directory name Web
- cd Web = goes inside the Web directory
- vim website.html = creates and open the file in vim. Paste the html and click esc button and type :wq

<br>
Create Dockerfile
<br>

vim Dockerfile (type the the commands below inside this file and save and quit) <br>
================================================== <br>
FROM nginx:latest <br>

COPY website.html /usr/share/nginx/html/index.html <br>

EXPOSE 80 <br>

CMD ["nginx", "-g", "daemon off;"] <br>


================================================== <br>

<br>

- docker build -t web-app:v1 . = builds the docker image from the dockerfile
- docker run -d --name website-container -p 8080:80 web-app:v1

- docker rm -f $(docker ps -a -q) = removes every container on machine
- docker rmi -f $(docker images -a -q) = removes every images on the machine

<br>
Advance Usage of Docker <br>

- sudo apt install -y docket.io docker-compose-v2 = This will install docker and docker compose at the same time without pressing yes or other permissions.
- sudo systemctl enable docker = enables docker
- sudo systemctl start docker = starts docker

<br>

- docker compose up -d --build =builds all docker projects. Creates images and creates the containers 

<br> How to delete everything and start from scratch? <br>

- docker compose down = it will turn off all the containers and images and delete them

- docker compose build --no-cache = it will build everything from scartch but will not bring back any old data

<br>

It's better to use this command. It brings back old data previously used. <br>

- docker compose up -d --build = This will build all images and containers with the last backup data