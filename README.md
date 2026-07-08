# ⚡ Energy Tracking Application

A comprehensive, production-ready full-stack application designed to monitor, track, and analyze energy consumption. Built using a robust Java Spring Boot backend, interactive React-Vite frontends with TailwindCSS, and MySQL for persistent data storage.

---

## 🏗️ Architecture & Tech Stack

The application is structured into three main modules orchestrated together using Docker:

1. **Backend API (`energy_tracking_backend`)**
   * **Framework:** Java 17, Spring Boot 3.x
   * **Persistence:** Spring Data JPA, Hibernate
   * **Database:** MySQL 8.0
   * **Build Tool:** Maven

2. **Dashboard Frontend (`my-project`)**
   * **Framework:** React 19 (Vite), TailwindCSS 3
   * **Libraries:** Axios, React Router, Lucide Icons, Motion

3. **Landing Page Frontend (`reactjs`)**
   * **Framework:** React 19 (Vite), TailwindCSS 4
   * **Libraries:** Axios, Lenis Scroll, Lucide Icons, Motion

---

## 🚀 Key Features

* **Real-time Monitoring:** Keep track of current energy draw and metrics dynamically.
* **Device Management:** Full CRUD operations to register, edit, and decommission smart meters or electrical appliances.
* **Granular Analytics:** View aggregated reports across different time frames (hourly, daily, weekly, monthly).
* **Sleek Aesthetics:** Premium dark-mode glassmorphic user interfaces built with Tailwind CSS.
* **Modular Configuration:** Fully decoupled clients and APIs utilizing environment variables for connection configurations.

---

## 🛠️ Installation & Setup

### Option 1: Running with Docker Compose (Recommended)

You can launch the entire ecosystem (MySQL, Backend, Dashboard, and Landing Page) in one command:

```bash
docker compose up --build -d
```

Once running, access the services at:
* **Landing Page:** [http://localhost:5173](http://localhost:5173)
* **Dashboard App:** [http://localhost:5174](http://localhost:5174)
* **Backend API:** [http://localhost:8080](http://localhost:8080)

To tear down the containers:
```bash
docker compose down
```

---

### Option 2: Running Locally

#### 1. Database Setup
* Ensure MySQL is running on `localhost:3306`.
* Default credentials: Username: `root`, Password: `loki`.
* Create the database if it doesn't autogenerate:
  ```sql
  CREATE DATABASE energy_tracker_db;
  ```

#### 2. Backend Setup
```bash
cd energy_tracking_backend
./mvnw spring-boot:run
```

#### 3. Frontend Setup
Choose either frontend and launch it:

**Dashboard App (`my-project`):**
```bash
cd my-project
npm install
npm run dev
```

**Landing Page (`reactjs`):**
```bash
cd reactjs
npm install
npm run dev
```
