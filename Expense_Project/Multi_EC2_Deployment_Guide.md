# Multi-EC2 Deployment Guide (App & Database)

In this setup, the application containers (UI + Backend) run on **EC2 #1**, while the MongoDB database runs on a separate **EC2 #2** instance.

## Overview of Changes
- Created a new `.env` file for environment configuration in EC2 #2 (Database).
- Created a new `docker-compose.yml` file in EC2 #2 (Database) to run the container/images on a different machine.
- Modified `docker-compose.yml` to support the split architecture.
- Modified /frontend/nginx/default.conf
- Modified /backend/src/server.js

---

## EC2 #2: Database Server Setup

### 1. Create `docker-compose.yml`
Create a `docker-compose.yml` file on the DB EC2 instance with the following configuration:

```yaml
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
```

### 2. Create `.env` File
In the same directory on the DB EC2 instance, create a `.env` file using the matching credentials from your App EC2 `.env` file:

```env
MONGO_INITDB_ROOT_USERNAME=<USERNAME_FROM_EC2_APP>
MONGO_INITDB_ROOT_PASSWORD=<PASSWORD_FROM_EC2_APP>
MONGO_INITDB_DATABASE=<DB_NAME_FROM_EC2_APP>
```

### 3. Configure Security Group Inbound Rules
In the AWS Console, update the **EC2 #2 (Database)** security group to allow traffic from the application server:
- **Type:** Custom TCP
- **Port range:** `27017`
- **Source:** `<PRIVATE_IPV4_OF_EC2_FROM_EC2#1 (UI+BACKEND)>/32`

---

## EC2 #1: Application Server (UI + Backend)

### 1. Create Root `.env` File
Inside the root `.env` file on the UI + Backend EC2 instance, configure the database connection string and CORS origin:

```env
MONGO_URI=mongodb://<DB_USERNAME>:<DB_PASSWORD>@<PRIVATE_IPV4_OF_EC2_DB>:27017/<DB_NAME>?authSource=admin
CORS_ORIGIN=http://<PUBLIC_IPV4_OF_EC2_UI+BACKEND>
```