# Day 01 – Introduction to Docker

## 1. What is Docker?

Docker is an open-source platform used to build, package, ship, and run applications inside containers.

In simple words, Docker allows developers to run applications in a separate environment called a **Container**.

It packages an application along with its required dependencies, libraries, and configuration files so that it can run consistently on different systems.

**Example:**

Suppose a developer creates a Node.js application on their laptop. It works perfectly on their machine but fails on another developer's system because of different Node.js versions or dependencies.

Docker solves this problem by packaging the application and its dependencies into a container.

**Remember:** Docker helps an application run consistently across different environments.

---

## 2. Why Do We Need Docker?

Before Docker, developers often faced problems when moving applications from one environment to another.

Some common problems were:

- Application works on my machine but not on another machine.
- Different operating system configurations.
- Different software and dependency versions.
- Difficult application deployment.
- Dependency conflicts between applications.
- Slow and complicated environment setup.

### How Docker Solves These Problems

- Provides a consistent environment.
- Packages applications with their dependencies.
- Makes application deployment easier.
- Helps isolate applications.
- Makes scaling applications easier.
- Supports portability across different environments.

---

## 3. What is Containerization?

Containerization is a technology that allows applications to run inside isolated environments called containers.

Each container contains the application and the dependencies required to run it.

**Example:**

Imagine you have three applications:

1. Node.js Application
2. Python Application
3. Java Application

Each application requires different dependencies and runtime environments.

Using Docker, you can run all three applications inside separate containers on the same machine.

---

## 4. What is a Container?

A container is a lightweight, isolated environment used to run an application.

A container includes:

- Application code
- Required libraries
- Dependencies
- Runtime environment
- Configuration

**Example:**

You can run an Nginx web server inside a Docker container without manually installing Nginx on your operating system.

Command:

```bash
docker run -d -p 8080:80 nginx
```

Now open:

```text
http://localhost:8080
```

You should see the Nginx welcome page.

---

## 5. What is a Docker Image?

A Docker Image is a read-only template used to create containers.

It contains the application code, dependencies, libraries, and instructions required to run an application.

**Example:**

The Nginx image is used to create Nginx containers.

Command:

```bash
docker pull nginx
```

This downloads the Nginx image from Docker Hub.

To check downloaded images:

```bash
docker images
```

**Remember:**

- Image = Template
- Container = Running instance of an image

---

## 6. Difference Between Docker Image and Container

| Docker Image | Docker Container |
|---|---|
| It is a template. | It is an instance of an image. |
| Read-only. | Has a writable container layer. |
| Used to create containers. | Used to run applications. |
| Can create multiple containers. | Runs an application process. |
| Example: nginx image. | Example: running nginx container. |

---

## 7. What is Docker Hub?

Docker Hub is a cloud-based registry where developers can find, download, and share Docker images.

It provides publicly available images such as:

- Nginx
- Ubuntu
- MySQL
- Python
- Node.js
- Redis

Website: https://hub.docker.com/

Example:

```bash
docker pull nginx
```

This command downloads the Nginx image from Docker Hub.

---



## 8. What is Docker Engine?

Docker Engine is the core technology that builds and runs Docker containers.

It consists of three major components:

1. Docker Daemon (dockerd)
2. Docker REST API
3. Docker CLI

### Docker Daemon

The Docker Daemon runs in the background and manages Docker objects such as images, containers, networks, and volumes.

### Docker REST API

It provides an interface through which Docker CLI and other clients communicate with the Docker Daemon.

### Docker CLI

Docker CLI is the command-line interface used to interact with Docker.

Example:

```bash
docker ps
```

This command communicates with the Docker Daemon to display running containers.

---



## 9. Difference Between Virtual Machine and Docker Container

| Virtual Machine | Docker Container |
|---|---|
| Runs a complete guest operating system. | Shares the host OS kernel. |
| Requires a hypervisor. | Uses a container runtime. |
| Generally heavier. | Generally lightweight. |
| Takes more resources. | Usually uses fewer resources. |
| Booting generally takes longer. | Containers generally start faster. |
| Provides a separate OS environment. | Provides process and resource isolation. |

**Example:**

A virtual machine runs its own guest operating system, whereas Docker containers share the host operating system kernel.

---

## 10. Advantages of Docker

1. **Portability:** Run applications consistently across supported environments.
2. **Lightweight:** Containers generally consume fewer resources than virtual machines.
3. **Scalability:** Run multiple instances of an application.
4. **Isolation:** Applications run in isolated environments.
5. **Fast Deployment:** Build and deploy applications efficiently.
6. **Consistency:** Reduces environment-related problems.
7. **DevOps Integration:** Works with CI/CD tools such as Jenkins and GitHub Actions.

---

## 13. Real-World Use Cases of Docker

Docker is widely used in software development and DevOps.

Some common use cases:

- Running web applications.
- Deploying backend applications.
- Running databases such as MySQL and PostgreSQL.
- Microservices architecture.
- CI/CD pipelines.
- Development and testing environments.
- Cloud application deployment.
- Kubernetes container orchestration.

---

## 14. Docker Basic Commands

| Command | Description |
|---|---|
| `docker --version` | Checks Docker version. |
| `docker info` | Displays Docker system information. |
| `docker pull nginx` | Downloads an Nginx image. |
| `docker images` | Lists downloaded images. |
| `docker ps` | Shows running containers. |
| `docker ps -a` | Shows all containers. |
| `docker run nginx` | Creates and starts a container. |
| `docker run -d nginx` | Runs a container in detached mode. |
| `docker stop <container_id>` | Stops a running container. |
| `docker start <container_id>` | Starts a stopped container. |
| `docker restart <container_id>` | Restarts a container. |
| `docker rm <container_id>` | Removes a stopped container. |
| `docker rmi <image_id>` | Removes an image. |
| `docker logs <container_id>` | Displays container logs. |
| `docker exec -it <container_id> sh` | Opens a shell inside a container. |

---

## 15. Hands-On Practical: Run Your First Docker Container

Let's run an Nginx web server using Docker.

### Step 1: Check Docker Version

```bash
docker --version
```

### Step 2: Download Nginx Image

```bash
docker pull nginx
```

### Step 3: Check Docker Images

```bash
docker images
```

### Step 4: Create and Run Container

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

Explanation:

- `docker run` – Creates and starts a container.
- `-d` – Runs the container in the background.
- `--name my-nginx` – Assigns a name to the container.
- `-p 8080:80` – Maps host port 8080 to container port 80.
- `nginx` – Specifies the Docker image.

### Step 5: Check Running Containers

```bash
docker ps
```

### Step 6: Open Browser

```text
http://localhost:8080
```

You should see the Nginx welcome page.

### Step 7: Check Container Logs

```bash
docker logs my-nginx
```

### Step 8: Stop Container

```bash
docker stop my-nginx
```

### Step 9: Remove Container

```bash
docker rm my-nginx
```

---


## 17. Interview Questions and Answers

**Q1. What is Docker?**

Docker is an open-source platform used to build, package, and run applications inside containers.

**Q2. What is a Docker Container?**

A Docker container is an isolated environment used to run an application and its dependencies.

**Q3. What is a Docker Image?**

A Docker image is a read-only template used to create containers.

**Q4. What is Docker Hub?**

Docker Hub is a cloud-based registry used to store and share Docker images.

**Q5. What is a Dockerfile?**

A Dockerfile is a text file containing instructions to build a Docker image.

**Q6. What is Docker Engine?**

Docker Engine is the core technology responsible for building and running Docker containers.

**Q7. What is the difference between an Image and a Container?**

An image is a template, whereas a container is an instance created from that image.

**Q8. What is Containerization?**

Containerization is the process of packaging and running applications inside isolated containers.

**Q9. Why is Docker used in DevOps?**

Docker helps standardize application environments and makes building, testing, and deploying applications easier.

**Q10. What is the difference between Docker and a Virtual Machine?**

Virtual machines run separate guest operating systems, whereas containers share the host OS kernel.

---



**Next Day:** Day 02 – Docker Installation and Environment Setup

Keep practicing Docker commands and understand each concept before moving to the next day.

**Happy Learning! 🚀**
