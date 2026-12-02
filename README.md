# CodeAlpha Web Server Using Docker

## Project Overview
This project demonstrates how to build and deploy a web server using Docker containerization and Nginx Alpine.

## Technologies Used
- Docker
- Nginx Alpine
- HTML
- Dockerfile

## Project Implementation
1. Created a Dockerfile using Nginx Alpine.
2. Created a simple website using HTML.
3. Built a Docker image named `my-web-server`.
4. Created and ran a Docker container.
5. Mapped port 8080 to port 80.
6. Verified the running container using `docker ps`.

## How to Run

Build the Docker image:

```bash
docker build -t my-web-server .
```

Run the container:

```bash
docker run -d -p 8080:80 --name my-web-server my-web-server
```

Open in browser:

http://localhost:8080

## Project Outcome
Successfully deployed a containerized web server using Docker and Nginx.

## Internship
CodeAlpha DevOps Internship
