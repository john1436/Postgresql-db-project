# 🐘 PostgreSQL + pgAdmin Docker Setup

This project runs **PostgreSQL** and **pgAdmin** using Docker with:
- A persistent volume for database data
- A Docker network for secure communication
- Environment variables for credentials

---

## 🧱 Commands

### 1️⃣ Create Volume & Network
```bash
docker volume create pgdata
docker network create pgnet


### 2️⃣ Run PostgreSQL

docker run -d \
  --name postgres-container \
  --network pgnet \
  -e POSTGRES_USER=admin \
  -e POSTGRES_PASSWORD=secret123 \
  -e POSTGRES_DB=mydb \
  -e PGDATA=/var/lib/postgresql/data/pgdata \
  -v pgdata:/var/lib/postgresql/data \
  -p 5432:5432 \
  postgres:latest

### 3️⃣ Run pgAdmin

docker run -d \
  --name pgadmin-container \
  --network pgnet \
  -e PGADMIN_DEFAULT_EMAIL=admin@demo.com \
  -e PGADMIN_DEFAULT_PASSWORD=admin123 \
  -p 8080:80 \
  dpage/pgadmin4

### 4️⃣ Access

pgAdmin: http://<EC2-PUBLIC-IP>:8080

PostgreSQL: Host = postgres-container, Port = 5432
