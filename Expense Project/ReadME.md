In this project we will be running docker container and images in one machine and run the DB in another EC2 Machine. <br>

- Created a new .env file
- Modified docker-compose-yml

<br>EC2 #2 Where DB will Stay <br>

- make a docker-compose.yml file

services:
  mongo:
    image: mongo:7
    container_name: expense-mongo
    restart: unless-stopped
    environment:
      MONGO_INITDB_ROOT_USERNAME: ${MONGO_INITDB_ROOT_USERNAME}
      MONGO_INITDB_ROOT_PASSWORD: ${MONGO_INITDB_ROOT_PASSWORD}
      MONGO_INITDB_DATABASE: ${MONGO_INITDB_DATABASE}
    ports:
      - "27017:27017"
    volumes:
      - mongo-data:/data/db
    networks:
      - db-net

volumes:
  mongo-data:

networks:
  db-net:
    driver: bridge


<br>

make a .env file on EC2 DB<br>

MONGO_INITDB_ROOT_USERNAME=<USERNAME from EC2 UI>
MONGO_INITDB_ROOT_PASSWORD=<Password FROM EC2 UI .env file>
MONGO_INITDB_DATABASE=<DB NAME FROM EC2 UI .env file>

<br>
inside root .env file in UI+Backend

MONGO_URI=mongodb://<DB_USERNAME>:<DB_PASSWORD>@<private ipv4 address from EC2 DB>/<DB_NAME>?authSource=admin
CORS_ORIGIN=<PUBLIC Public IPv4 address from EC2 UI>


<br>

on EC2 security inbound rule add this port : <br>

- port range: 27017
- source: Private IPv4 addresses from EC2 UI/32