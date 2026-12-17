# 🎬 Hari's Theater — Movie Ticket Booking System

A full-stack 3-tier multiplex ticket booking application (**Angular**, **Spring Boot**, **MySQL**) containerized with **Docker Compose**, served via an **Nginx** reverse proxy, automated with **Jenkins CI/CD**, and ready for **AWS EC2** deployment.

## Repository Structure

```text
Movie-ticket-booking/
├── backend/                           # Spring Boot REST API
├── frontend/                          # Angular SPA + Nginx config
├── AWS-SETUP-THEATER-APPLICATION.html # Printable AWS EC2 setup guide
├── DOCUMENT.html                      # Project documentation
├── JENKINS-SETUP.html                 # Jenkins CI/CD setup guide
├── Jenkinsfile                        # Declarative CI/CD pipeline
├── docker-compose.yml                 # Multi-container orchestration
└── start-app.bat                      # Local Windows launcher
```

---

## 1. AWS Cloud Architecture Overview

```text
Patron Web Browser (Public Internet)
       │
       ▼ Inbound Ports 80 (HTTP) / 443 (HTTPS)
┌────────────────────────────────────────────────────────────────────────┐
│               AWS EC2 Instance (Security Group Filtered)               │
│                                                                        │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                    cinema-frontend Container                     │  │
│  │                     (Nginx Reverse Proxy)                        │  │
│  │  ├── Serves Angular Static Artifacts & Posters (/movies/*.jpeg)  │  │
│  │  └── Reverse Proxies API Calls (/api/...) ──────────────────┐    │  │
│  └─────────────────────────────────────────────────────────────┼────┘  │
│                                                                │       │
│                                                                ▼ :8080 │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                     cinema-backend Container                     │  │
│  │                    (Spring Boot 3.x REST API)                    │  │
│  │  ├── Movie Catalog Engine (3 Multiplex Screens)                  │  │
│  │  └── Reservation & Boarding Pass Generator Service               │  │
│  └─────────────────────────────┬────────────────────────────────────┘  │
│                                │                                       │
│                                ▼ Port 3306 (Internal Bridge)           │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │                      cinema-mysql Container                      │  │
│  │               (MySQL 8.0 with Persistent Volume)                 │  │
│  │  └── Database Schema: ticket_booking                             │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Step 1: Launch an AWS EC2 Instance

1. Sign in to the **AWS Management Console** and open the **EC2 Dashboard**.
2. Click **Launch instance** and configure:
   - **Name:** `haris-theater-production`
   - **AMI:** `Amazon Linux 2023 AMI` (64-bit x86_64)
   - **Instance Type:** `t3.small` (2 vCPU, 2 GiB RAM) or `t2.medium`
   - **Key pair (login):** Use an existing `.pem` key pair or create one saved as `haris-theater-key.pem`
3. **Security Group Inbound Rules:**

| Rule Type | Port Range | Source CIDR | Purpose |
| :--- | :--- | :--- | :--- |
| **SSH** | `22` | `My IP` (or `0.0.0.0/0`) | Remote SSH administration |
| **HTTP** | `80` | `0.0.0.0/0` | Public web access (Nginx) |
| **HTTPS** | `443` | `0.0.0.0/0` | Encrypted HTTPS traffic |
| **Custom TCP** | `8080` | `0.0.0.0/0` | Direct Spring Boot REST API validation |

4. **Storage:** Increase the root EBS volume to at least **20 GiB** (`gp3`).
5. Click **Launch instance**.

---

## 3. Step 2: Connect via SSH

```bash
# Linux/macOS: Set read-only key permissions
chmod 400 haris-theater-key.pem

# Connect using your EC2 Public IPv4 address
ssh -i "haris-theater-key.pem" ec2-user@<YOUR_EC2_PUBLIC_IP>
```

---

## 4. Step 3: Install Docker, Docker Compose & Git (Amazon Linux 2023)

```bash
# 1. Update packages
sudo dnf update -y

# 2. Install Docker and Git
sudo dnf install -y docker git

# 3. Enable and start Docker
sudo systemctl enable --now docker

# 4. Add ec2-user to the docker group
sudo usermod -aG docker ec2-user

# 5. Install Docker Compose v2 plugin
DOCKER_CONFIG=${DOCKER_CONFIG:-/usr/local/lib/docker/cli-plugins}
sudo mkdir -p $DOCKER_CONFIG
sudo curl -SL "https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64" -o $DOCKER_CONFIG/docker-compose
sudo chmod +x $DOCKER_CONFIG/docker-compose

# 6. Refresh group membership
newgrp docker

# 7. Verify installation
docker --version
docker compose version
git --version
```

---

## 5. Step 4: Clone the Repository onto EC2

```bash
cd ~
git clone <YOUR_GITHUB_REPOSITORY_URL> Movie-ticket-booking
cd Movie-ticket-booking
```

*Alternative (Direct SCP upload from Windows PowerShell):*

```powershell
scp -i "haris-theater-key.pem" -r "H:\PROJECT\Movie-ticket-booking" ec2-user@<YOUR_EC2_PUBLIC_IP>:~/Movie-ticket-booking
```

---

## 6. Step 5: `docker-compose.yml` Configuration

Ensure `docker-compose.yml` in the project root matches the setup below:

```yaml
version: '3.8'

services:
  # 1. MySQL 8.0 Database Engine
  mysql-db:
    image: mysql:8.0
    container_name: cinema-mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: ticket_booking
    ports:
      - "3306:3306"
    volumes:
      - db_data:/var/lib/mysql
      - ./backend/src/main/resources/data.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - cinema-net

  # 2. Spring Boot 3.x Backend Application
  backend:
    build:
      context: ./backend
      dockerfile: Dockerfile
    container_name: cinema-backend
    restart: on-failure
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql-db:3306/ticket_booking?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: rootpassword
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
    ports:
      - "8080:8080"
    depends_on:
      - mysql-db
    networks:
      - cinema-net

  # 3. Angular 17/18 Frontend with Nginx Reverse Proxy
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
    container_name: cinema-frontend
    restart: always
    ports:
      - "80:80"
    depends_on:
      - backend
    networks:
      - cinema-net

volumes:
  db_data:

networks:
  cinema-net:
    driver: bridge
```

---

## 7. Step 6: Launch and Verify Containers

```bash
# Build images and start all services in detached mode
docker compose up -d --build

# Check container status
docker compose ps
```

Confirm `cinema-mysql`, `cinema-backend`, and `cinema-frontend` all show status **Up**.

---

## 8. Step 7: Live Verification

1. **Web Application:** Open `http://<YOUR_EC2_PUBLIC_IP>` and verify the theater title, address, live digital clock, and all 9 movie posters across **Screen 1**, **Screen 2**, and **Screen 3** load properly.
2. **Booking Flow:** Select a movie, pick a showtime (Morning, Matinee, or Night), choose an available seat, enter passenger details, and confirm the booking to generate the printable boarding pass.
3. **REST API Check:** Open `http://<YOUR_EC2_PUBLIC_IP>:8080/api/movies` to verify the backend JSON response.

---

## 9. Step 8: Configure Systemd for Auto-Recovery

```bash
sudo bash -c 'cat << EOF > /etc/systemd/system/haris-theater.service
[Unit]
Description=Haris Theater Docker Compose Service
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/home/ec2-user/Movie-ticket-booking
ExecStart=/usr/local/lib/docker/cli-plugins/docker-compose up -d
ExecStop=/usr/local/lib/docker/cli-plugins/docker-compose down
TimeoutStartSec=0

[Install]
WantedBy=multi-user.target
EOF'

sudo systemctl daemon-reload
sudo systemctl enable haris-theater.service
```

---

## 10. Maintenance Command Reference

| Operation | Command |
| :--- | :--- |
| **Pull Updates & Rebuild** | `git pull && docker compose up -d --build` |
| **Stream All Logs** | `docker compose logs -f` |
| **Stream Backend Logs** | `docker compose logs -f backend` |
| **Query Database** | `docker exec -it cinema-mysql mysql -uroot -prootpassword ticket_booking -e "SELECT * FROM bookings ORDER BY id DESC LIMIT 5;"` |
| **Stop Cluster** | `docker compose stop` |
| **Tear Down Cluster** | `docker compose down` |
| **Prune Build Cache** | `docker system prune -af` |
