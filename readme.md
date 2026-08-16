# 🐳 WordPress Deployment Using Docker Compose on AWS EC2

##  Project Overview

This project demonstrates the deployment of a **WordPress application with MySQL** on an **AWS EC2 instance using Docker Compose**.

Docker Compose is used to define and manage multiple containers as a single application. The project consists of:

* **WordPress Container** — Runs the WordPress application.
* **MySQL Container** — Provides the database for WordPress.
* **Docker Volume** — Provides persistent storage for MySQL data.

The WordPress application communicates with the MySQL container through the Docker Compose service name.

---
##  Technologies Used

| Technology     | Purpose                                |
| -------------- | -------------------------------------- |
| AWS EC2        | Hosts the application                  |
| Docker         | Containerization                       |
| Docker Compose | Multi-container application management |
| WordPress      | Web application                        |
| MySQL          | Database                               |
| Docker Volume  | Persistent database storage            |
| Linux          | Server environment                     |
| SSH            | Remote server access                   |

## Architecture Overview 

![alt text](images/architecutre.png)

### Architecture Flow

```text
User Browser
     │
     │ HTTP Request
     ▼
EC2 Public IP 
     │
     ▼
WordPress Container
     │
     │ Database Connection
     ▼
MySQL Container
     │
     ▼
Docker Volume
```

---



---

#  Deployment Steps

## Step 1: Launch an AWS EC2 Instance

Launch an EC2 instance from the AWS Management Console.
![alt text](images/wc2.png)

After launching the instance, connect to it using SSH.

```bash
ssh -i your-key.pem ec2-user@<EC2-PUBLIC-IP>
```
![alt text](images/wc3.png)

---

## Step 2: Install Docker

Install Docker on the EC2 instance:

```bash
sudo yum install docker -y
```
![alt text](images/wc4.png)

---

## Step 3: Start & Enable the Docker Service
Enable Docker so that it automatically starts when the EC2 instance boots 

```bash
sudo systemctl start docker
sudo systemctl enable docker
sudo systemctl status docker

```
You should see Docker in an **active (running)** state.
![alt text](images/wc5.png)

---

## Step 4: Add `ec2-user` to the Docker Group

Add the `ec2-user` to the Docker group:

```bash
sudo gpasswd -a ec2-user docker
```

This allows the `ec2-user` to execute Docker commands without using `sudo`.
![alt text](images/wc6.png)

---

## Step 5: Create the Project Directory

Create a directory for the WordPress project:

```bash
mkdir wordpress
cd wordpress
```
![alt text](images/wc7.png)

---

## Step 6: Install Docker Compose

Download Docker Compose :

```bash
sudo curl -L "https://github.com/docker/compose/releases/download/v2.29.7/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
```

![alt text](images/wc8.png)

Make Docker Compose executable:

```bash
sudo chmod +x /usr/local/bin/docker-compose
```

Verify the installation:

```bash
docker-compose version
```

Expected output will display the installed Docker Compose version.

![alt text](images/wc9.png)

---

##  Step 7: Create the Docker Compose File

Create the Docker Compose configuration file:

```bash
vim docker-compose.yml
```

Add the following configuration:

```yaml
services:
  myapp:
    image: wordpress
    ports:
      - "80:80"
    environment:
      WORDPRESS_DB_HOST: mydb
      WORDPRESS_DB_USER: root
      WORDPRESS_DB_PASSWORD: root
      WORDPRESS_DB_NAME: wordpressdb
    depends_on:
      - mydb

  mydb:
    image: mysql
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: wordpressdb
    volumes:
      - myvol:/var/lib/mysql/

volumes:
  myvol:
```
![alt text](images/wc11.png)

---

## Docker Compose Configuration Explained

####  WordPress Service

```yaml
wordpress:
  image: wordpress
```

Runs the WordPress Docker image.

---

#### Port Mapping

```yaml
ports:
  - "80:80"
```
 
 Maps EC2 port 80 to the WordPress container port 80.

---

#### Database Configuration

```yaml
environment:
  WORDPRESS_DB_HOST: mydb
  WORDPRESS_DB_USER: root
  WORDPRESS_DB_PASSWORD: root
  WORDPRESS_DB_NAME: wordpressdb
```

 Configures WordPress to connect to the MySQL database using the mydb service name.

---

#### Service Dependency

```yaml
depends_on:
  - mydb
```
Ensures WordPress depends on the MySQL service.

---

#### MySQL Service

```yaml
mydb:
  image: mysql
```
Uses MySQL as the WordPress database.

---

#### MySQL Configuration

```yaml
environment:
  MYSQL_ROOT_PASSWORD: root
  MYSQL_DATABASE: wordpressdb
```

Sets the MySQL root password and creates the wordpressdb database.

---

####  Docker Volume

```yaml
volumes:
  - myvol:/var/lib/mysql/
```

Stores MySQL data persistently using the myvol Docker volume.

---

## 8: Start the Application

Start the WordPress and MySQL services in detached mode:

```bash
docker-compose up -d
```

The `-d` option runs the containers in the background.

Docker Compose will:

1. Pull the required Docker images.
2. Create the WordPress container.
3. Create the MySQL container.
4. Create the Docker volume.
5. Create the Docker network.
6. Start both services.
![alt text](images/wc12.png)

---

## 9 : Verify Running Containers

Check the running Docker containers:

```bash
docker ps
```

You should see both:

```text
WordPress container
MySQL container
```
![alt text](images/wc13.png)
---

## 10 : Access the WordPress Application

Open a web browser and enter: <EC2-PUBLIC-IP>

![alt text](images/wc14.png)
![alt text](images/wc15.png)
![alt text](images/wc16.png)
![alt text](images/wc17.png)

---





#  Key Features

* WordPress deployed using Docker
* MySQL deployed in a separate container
* Docker Compose used to manage multiple containers
* WordPress and MySQL communicate through Docker networking
* Port 80 exposed for HTTP access
* Docker volume used for database persistence
* Application hosted on AWS EC2
* Reproducible deployment using a single Compose file
* Simple container lifecycle management


---



# Project Summary

This project demonstrates how to deploy a **multi-container WordPress application on AWS EC2 using Docker Compose**.

By defining WordPress, MySQL, networking, and persistent storage in a single `docker-compose.yml` file, the complete application can be deployed and managed using simple Docker Compose commands.

The project provides practical experience with **AWS EC2, Docker, Docker Compose, container networking, persistent storage, Linux administration, and application deployment**.

#  Author

**Ankita Jagtap**

 AWS Cloud & DevOps Engineer

---
