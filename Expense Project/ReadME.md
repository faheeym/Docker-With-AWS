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

make a .env file <br>

MONGO_INITDB_ROOT_USERNAME=expense_admin
MONGO_INITDB_ROOT_PASSWORD=hello1234
MONGO_INITDB_DATABASE=expense_tracker