# Docker POC – .NET Application

This repository contains a **Proof of Concept (POC)** demonstrating how to **use Docker with a .NET application**.  
It shows how to containerize a .NET app, build Docker images, and run the application inside a Docker container.

---

## 🚀 Purpose

- Learn how Docker works with .NET applications
- Understand containerization concepts
- Run a .NET application consistently across environments
- Serve as a starter template for Dockerizing .NET apps

---

## 🛠️ Technologies Used

- .NET (Core / 6 / 7 – update as applicable)
- Docker
- Docker CLI

---

## 📁 Project Structure



docker-POC/
│── Dockerfile
│── .dockerignore
│── src/
│ └── Application code
│── README.md


---

## ⚙️ Prerequisites

Make sure you have the following installed:

- [.NET SDK](https://dotnet.microsoft.com/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop)

Verify installations:
```bash
dotnet --version
docker --version

🐳 Docker Setup
1️⃣ Build Docker Image
docker build -t dotnet-docker-poc .

2️⃣ Run Docker Container
docker run -p 8080:80 dotnet-docker-poc


Application will be available at:
http://localhost:8080

▶️ Run Without Docker (Optional)
dotnet restore
dotnet build
dotnet run

📌 Key Learnings

Writing a Dockerfile for .NET

Building Docker images

Running .NET applications in containers

Understanding containerized deployments
