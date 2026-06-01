# 🚀 Microservices Containerization Assessment

## 📋 Overview

This project demonstrates the containerization and orchestration of a Node.js microservices application using **Docker** and **Docker Compose**.

The solution includes:

* ✅ User Service
* ✅ Product Service
* ✅ Order Service
* ✅ Gateway Service
* ✅ Dockerfiles for each service
* ✅ Docker Compose orchestration
* ✅ Shared Docker network
* ✅ Local containerized deployment
* ✅ Service validation and testing

---

# 🏗️ Architecture

```text
                    Docker Network
             (microservices-network)

                         │
                         ▼

                 +----------------+
                 | Gateway Service|
                 |    Port 3003   |
                 +--------+-------+
                          |
        -----------------------------------------
        |                   |                   |
        ▼                   ▼                   ▼

+---------------+   +---------------+   +---------------+
| User Service  |   | Product Service|   | Order Service |
|   Port 3000   |   |   Port 3001    |   |   Port 3002   |
+---------------+   +---------------+   +---------------+
```

---

# 📂 Project Structure

```text
Microservices/
├── user-service/
│   ├── Dockerfile
│   ├── package.json
│   └── app.js
│
├── product-service/
│   ├── Dockerfile
│   ├── package.json
│   └── app.js
│
├── order-service/
│   ├── Dockerfile
│   ├── package.json
│   └── app.js
│
├── gateway-service/
│   ├── Dockerfile
│   ├── package.json
│   └── app.js
│
├── docker-compose.yml
└── README.md
```

---

# 🐳 Dockerfile Implementation

Each microservice contains an individual Dockerfile with the following responsibilities:

* Uses lightweight Node.js Alpine image
* Creates isolated application workspace
* Installs application dependencies
* Copies source code
* Exposes service-specific ports
* Starts the application using npm

Example:

```dockerfile
FROM node:20-alpine

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm","start"]
```

---

# 🌐 Docker Networking

A dedicated Docker bridge network is configured for inter-service communication.

```yaml
networks:
  microservices-network:
    driver: bridge
```

Services communicate internally using service names:

```text
http://user-service:3000
http://product-service:3001
http://order-service:3002
```

Benefits:

* Service discovery
* Network isolation
* Container-to-container communication
* No hardcoded IP addresses

---

# ⚙️ Docker Compose Configuration

Docker Compose orchestrates all services using a single command.

Features:

* Multi-container deployment
* Port mapping
* Shared network configuration
* Dependency management
* Simplified application startup

---

# 🚀 Getting Started

## Prerequisites

Install:

* Docker Desktop
* Docker Compose

Verify installation:

```bash
docker --version
docker compose version
```

---

# 🔨 Build Containers

```bash
docker compose build
```

Rebuild without cache:

```bash
docker compose build --no-cache
```

---

# ▶️ Start Application

```bash
docker compose up -d
```

Verify running containers:

```bash
docker ps
```

Expected services:

```text
user-service
product-service
order-service
gateway-service
```

---

# 🧪 Testing

## Service Endpoints

| Service         | Port |
| --------------- | ---- |
| User Service    | 3000 |
| Product Service | 3001 |
| Order Service   | 3002 |
| Gateway Service | 3003 |

### Browser Testing

```text
http://localhost:3000
http://localhost:3001
http://localhost:3002
http://localhost:3003
```

### Curl Testing

```bash
curl http://localhost:3000

curl http://localhost:3001

curl http://localhost:3002

curl http://localhost:3003
```

---

# 📊 Validation

## Running Containers

```bash
docker ps
```

## View Logs

```bash
docker compose logs
```

Specific service:

```bash
docker compose logs user-service

docker compose logs product-service

docker compose logs order-service

docker compose logs gateway-service
```

---

# 🔍 Network Validation

List Docker networks:

```bash
docker network ls
```

Inspect application network:

```bash
docker network inspect microservices_microservices-network
```

Validation confirms:

* user-service attached
* product-service attached
* order-service attached
* gateway-service attached

---

# 🛠️ Troubleshooting

## Container Exits Immediately

Check logs:

```bash
docker compose logs
```

Possible causes:

* Missing npm start script
* Application startup failure
* Port conflicts

---

## Port Already In Use

Check active processes:

```bash
netstat -ano
```

Or modify host port mapping in:

```yaml
ports:
  - "8080:3000"
```

---

## Rebuild Everything

```bash
docker compose down

docker compose build --no-cache

docker compose up -d
```

---

# ✅ Assessment Requirements Coverage

| Requirement             | Status      |
| ----------------------- | ----------- |
| Dockerfile Creation     | ✅ Completed |
| Node Base Image         | ✅ Completed |
| Working Directory       | ✅ Completed |
| Dependency Installation | ✅ Completed |
| Port Exposure           | ✅ Completed |
| CMD Instruction         | ✅ Completed |
| Docker Compose          | ✅ Completed |
| Shared Network          | ✅ Completed |
| Local Validation        | ✅ Completed |
| Service Accessibility   | ✅ Completed |
| Documentation           | ✅ Completed |

---

# 👨‍💻 Author

**Manikandan Muthu**

Senior Software Engineer

GitHub Repository:

https://github.com/Mani-here/cloud-and-containers-assessment
