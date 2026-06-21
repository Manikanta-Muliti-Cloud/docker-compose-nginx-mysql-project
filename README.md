# Docker Compose Nginx MySQL Project

## Overview

This project demonstrates deploying Nginx and MySQL containers using Docker Compose on AWS EC2.

## Technologies Used

* AWS EC2
* Ubuntu
* Docker
* Docker Compose
* Nginx
* MySQL

## Architecture

Browser
|
EC2 Public IP : 8081
|
Nginx Container
|
Docker Network
|
MySQL Container

## Docker Compose File

```yaml
services:
  nginx:
    image: nginx
    ports:
      - "8081:80"

  mysql:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: admin123
```

## Commands Used

docker compose up -d

docker ps

docker network ls

docker network inspect compose-project_default

docker compose down

## Learning Outcomes

* Docker Compose
* Multi Container Deployment
* Docker Networking
* Nginx Deployment
* MySQL Deployment
* AWS EC2 Hosting

## Author

Pillimetla Manikanta

