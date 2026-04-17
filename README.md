# Docker Learning & Implementation Guide

## Introduction

This document outlines my practical Docker learning journey, covering essential concepts, hands-on implementation, and real-world troubleshooting. It demonstrates proficiency in containerization, orchestration, and DevOps workflows.

---

## What is Docker?

Docker is a containerization platform that packages applications with their dependencies into standardized units called **containers**. Containers are lightweight, portable, and ensure consistency across development, testing, and production environments.

**Why Docker matters:**
- Eliminates "works on my machine" problems
- Speeds up deployment and scaling
- Reduces infrastructure costs
- Improves collaboration between teams

---

## Key Concepts

### Images
A **Docker image** is a blueprint for creating containers. It contains:
- Application code
- Runtime environment
- Dependencies and libraries
- Configuration files

Images are built from a `Dockerfile` and stored as layers for efficiency.

### Containers
A **container** is a running instance of an image. Multiple containers can run from the same image with different configurations.

**Key differences:**
| Aspect | Image | Container |
|--------|-------|-----------|
| Type | Blueprint (read-only) | Running instance (writable) |
| Storage | On disk | In memory (+ volumes for persistence) |
| Lifecycle | Permanent | Temporary (unless data is persisted) |

### Layers & Caching
Docker images are built in layers, each representing a step in the Dockerfile:
```dockerfile
FROM node:16                    # Layer 1
WORKDIR /app                    # Layer 2
COPY package*.json ./           # Layer 3
RUN npm install                 # Layer 4
COPY . .                        # Layer 5
EXPOSE 3000                     # Layer 6
CMD ["npm", "start"]            # Layer 7
```

**Caching:** Docker caches layers. If a layer hasn't changed, it reuses the cached version, speeding up builds.

**Best practice:** Order Dockerfile commands from least to most frequently changing to maximize cache hits.

---

## Docker CLI Commands Cheat Sheet

### Image Operations
```bash
# Build an image
docker build -t image-name:tag .

# List images
docker images

# Remove an image
docker rmi image-name:tag

# Search Docker Hub
docker search image-name

# Pull an image
docker pull image-name:tag
```

### Container Operations
```bash
# Run a container
docker run -d --name container-name -p 8080:3000 image-name

# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# View container logs
docker logs container-name
docker logs -f container-name  # Follow logs

# Execute command in container
docker exec -it container-name bash

# Stop a container
docker stop container-name

# Start a stopped container
docker start container-name

# Remove a container
docker rm container-name

# View container resource usage
docker stats
```

### Volume & Network Operations
```bash
# Create a volume
docker volume create volume-name

# List volumes
docker volume ls

# Remove a volume
docker volume rm volume-name

# Create a network
docker network create network-name

# List networks
docker network ls
```

---

## Dockerizing a Node.js Application

### Dockerfile Example
```dockerfile
# Use official Node.js runtime as base image
FROM node:16

# Set working directory
WORKDIR /app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Define startup command
CMD ["npm", "start"]
```

### Key Points
- **FROM:** Always start with a base image (minimal and secure)
- **WORKDIR:** Isolates application files in container
- **COPY:** Copy only necessary files; use `.dockerignore` for exclusions
- **RUN:** Execute commands during build (e.g., npm install)
- **EXPOSE:** Documents which ports the app uses (doesn't actually publish)
- **CMD:** Default command when container starts

### Build & Run
```bash
# Build the image
docker build -t my-node-app:1.0 .

# Run the container
docker run -d --name my-app-container -p 8080:3000 my-node-app:1.0

# Access the app
# Open browser: http://localhost:8080
```

---

## MongoDB + Mongo Express Setup

### Using Docker Compose
Create a `docker-compose.yml` file for multi-container orchestration:

```yaml
version: '3.8'

services:
  mongodb:
    image: mongo:5.0
    container_name: mongodb
    ports:
      - "27017:27017"
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password123
    volumes:
      - mongo-data:/data/db
    networks:
      - app-network

  mongo-express:
    image: mongo-express:latest
    container_name: mongo-express
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_ADMINUSERNAME: admin
      ME_CONFIG_MONGODB_ADMINPASSWORD: password123
      ME_CONFIG_MONGODB_URL: mongodb://admin:password123@mongodb:27017/
    depends_on:
      - mongodb
    networks:
      - app-network

  node-app:
    build: .
    container_name: node-app
    ports:
      - "3000:3000"
    environment:
      MONGODB_URI: mongodb://admin:password123@mongodb:27017/myapp?authSource=admin
    depends_on:
      - mongodb
    networks:
      - app-network

volumes:
  mongo-data:

networks:
  app-network:
    driver: bridge
```

### Docker Compose Commands
```bash
# Start all services
docker-compose up -d

# View logs
docker-compose logs -f

# Stop all services
docker-compose down

# Stop and remove volumes
docker-compose down -v
```

### Connecting Node.js to MongoDB
```javascript
const mongoose = require('mongoose');

const mongoURI = process.env.MONGODB_URI || 'mongodb://localhost:27017/myapp';

mongoose.connect(mongoURI, {
  useNewUrlParser: true,
  useUnifiedTopology: true,
});

mongoose.connection.on('connected', () => {
  console.log('Connected to MongoDB');
});

mongoose.connection.on('error', (err) => {
  console.error('MongoDB connection error:', err);
});
```

---

## Docker Volumes

### Why Volumes?
Containers are ephemeral. When a container stops, its data is lost. Volumes provide persistent storage.

### Volume Types

#### Named Volumes (Recommended)
```bash
# Create a volume
docker volume create my-volume

# Run container with volume
docker run -d -v my-volume:/data my-image

# List volumes
docker volume ls

# Inspect volume
docker volume inspect my-volume
```

#### Bind Mounts
Maps host directory to container directory:
```bash
docker run -d -v /host/path:/container/path my-image
```

**Use case:** Development environments (live code reloading)

#### Anonymous Volumes
```bash
docker run -d -v /data my-image
```

### Docker Compose Volume Example
```yaml
services:
  mongodb:
    image: mongo:5.0
    volumes:
      - mongo-data:/data/db      # Named volume
      - ./config:/config         # Bind mount

volumes:
  mongo-data:
```

---

## Docker Networking

Docker provides multiple networking options for container communication.

### Bridge Network (Default)
- Containers can communicate via container name as hostname
- Isolated from host network
- Best for multi-container applications

```bash
# Create a custom bridge network
docker network create my-network

# Run containers on the network
docker run -d --network my-network --name web my-image
docker run -d --network my-network --name db mongo:5.0

# Containers can access each other: web → db:27017
```

### Host Network
- Container shares host network stack
- Direct access to host ports
- Lower latency (no NAT overhead)

```bash
docker run -d --network host my-image
```

**Use case:** Performance-critical applications

### None Network
- No network access
- Completely isolated

```bash
docker run -d --network none my-image
```

**Use case:** Security-sensitive tasks

### Docker Compose Networking
Docker Compose automatically:
- Creates a default network
- Allows service-to-service communication by service name

```yaml
services:
  app:
    build: .
    depends_on:
      - db
  db:
    image: mongo:5.0

# app can connect to db via: mongodb://db:27017/
```

---

## Common Errors & Troubleshooting

### Error: "Port already in use"
```bash
# Find process using port
netstat -ano | findstr :8080  # Windows
lsof -i :8080                 # macOS/Linux

# Kill process or use different port
docker run -p 8081:3000 my-image
```

### Error: "Container exited immediately"
```bash
# Check logs
docker logs container-name

# Run with interactive TTY
docker run -it my-image /bin/bash
```

### Error: "mongodb: name not known"
- **Cause:** MongoDB container not on same network
- **Solution:** Use `--network` flag or Docker Compose

```bash
docker run -d --network my-network --name mongodb mongo:5.0
```

### Error: "Cannot connect to /var/run/docker.sock"
- **Cause:** Docker daemon not running or permission issue
- **Solution (Windows):** Start Docker Desktop

### Error: "Insufficient disk space"
```bash
# Clean up unused images, containers, volumes
docker system prune -a
```

### Permission Denied Errors
- **Cause:** User not in docker group (Linux)
- **Solution:** 
```bash
sudo usermod -aG docker $USER
newgrp docker
```

---

## Docker Hub

### Push Image to Docker Hub

1. **Tag the image:**
```bash
docker tag my-app:1.0 username/my-app:1.0
docker tag my-app:1.0 username/my-app:latest
```

2. **Login to Docker Hub:**
```bash
docker login
```

3. **Push the image:**
```bash
docker push username/my-app:1.0
docker push username/my-app:latest
```

### Pull Image from Docker Hub

```bash
# Pull specific version
docker pull username/my-app:1.0

# Pull latest
docker pull username/my-app:latest

# Run
docker run -d -p 8080:3000 username/my-app:latest
```

### Best Practices
- Use semantic versioning (v1.0.0, v1.1.0, etc.)
- Always push a `latest` tag for the current stable version
- Keep images minimal (use multi-stage builds for smaller images)

---

## Multi-Stage Builds (Optimization)

Reduce image size by separating build and runtime stages:

```dockerfile
# Stage 1: Build
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install

# Stage 2: Runtime
FROM node:16-alpine
WORKDIR /app
COPY --from=builder /app/node_modules ./node_modules
COPY . .
EXPOSE 3000
CMD ["npm", "start"]
```

**Benefits:**
- Smaller final image size
- Faster deployments
- Reduced security surface area

---

## Key Learnings & Takeaways

### Architectural Understanding
- Docker isolates applications into portable, lightweight containers
- Images are immutable blueprints; containers are mutable instances
- Layers enable efficient builds and storage through caching

### Practical Skills
- Built and containerized a full-stack application (Node.js + MongoDB)
- Orchestrated multi-container environments using Docker Compose
- Persisted data using volumes and managed networking
- Debugged container issues using logs, exec, and stats commands
- Published images to Docker Hub for distribution

### DevOps Mindset
- Consistency across environments reduces deployment risks
- Infrastructure-as-Code (Dockerfile, docker-compose.yml) enables reproducibility
- Health monitoring and logging are critical for production reliability
- Automation through containerization accelerates development cycles

### Production-Ready Practices
- Use semantic versioning for images
- Implement health checks in containers
- Leverage multi-stage builds for optimization
- Document environment variables and configuration
- Monitor container resource usage and performance
- Keep images minimal and secure

---

## Resources

- [Docker Official Documentation](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Best Practices for Writing Dockerfiles](https://docs.docker.com/develop/dev-best-practices/)

---

**Last Updated:** April 2026  
**Version:** 1.0
