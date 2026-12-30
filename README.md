# 🚀 DSA Practice Sheet – Microservices-Based Learning Platform

A scalable, full-stack **Data Structures and Algorithms (DSA) learning and interview preparation platform** built using React.js, Tailwind CSS, Java 21, and Spring Boot Microservices.

The platform provides a structured environment for practicing DSA questions, managing user progress, submitting reviews, and tracking leaderboard rankings. Its backend follows a distributed microservices architecture with centralized API routing and dynamic service discovery.

\<p align="center">   \<img src="[https://img.shields.io/badge/Java-21-orange?style=for-the-badge&logo=openjdk](https://img.shields.io/badge/Java-21-orange?style=for-the-badge\&logo=openjdk)" />   \<img src="[https://img.shields.io/badge/Spring%20Boot-Microservices-6DB33F?style=for-the-badge&logo=springboot](https://img.shields.io/badge/Spring%20Boot-Microservices-6DB33F?style=for-the-badge\&logo=springboot)" />   \<img src="[https://img.shields.io/badge/React.js-Frontend-61DAFB?style=for-the-badge&logo=react](https://img.shields.io/badge/React.js-Frontend-61DAFB?style=for-the-badge\&logo=react)" />   \<img src="[https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge\&logo=postgresql)" />   \<img src="[https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge&logo=docker](https://img.shields.io/badge/Docker-Containerization-2496ED?style=for-the-badge\&logo=docker)" /> \</p>

\<p align="center">   \<a href="[https://dsa-practice-sheet-frontend.onrender.com/](https://dsa-practice-sheet-frontend.onrender.com/)">\<strong>🌐 Live Application\</strong>\</a> •   \<a href="[https://github.com/ashish9753](https://github.com/ashish9753)">\<strong>GitHub Profile\</strong>\</a> \</p>

---

## 📌 Project Overview

DSA Practice Sheet is designed to help students and software engineering aspirants prepare for technical interviews through organized DSA questions and progress tracking.

The application uses an independent microservices architecture, where each service manages a specific business responsibility. This separation improves modularity, maintainability, and independent service development and deployment.

## 🛠️ Technology Stack

| Category             | Technologies               |
| -------------------- | -------------------------- |
| Frontend             | React.js, Tailwind CSS     |
| Programming Language | Java 21                    |
| Backend Framework    | Spring Boot                |
| Data Persistence     | Spring Data JPA, Hibernate |
| Database             | PostgreSQL                 |
| Architecture         | Microservices              |
| Service Discovery    | Netflix Eureka Server      |
| API Gateway          | Spring Cloud Gateway       |
| Authentication       | JWT                        |
| Password Security    | BCrypt                     |
| Containerization     | Docker                     |
| Deployment           | Render                     |
| Build Tool           | Maven                      |
| API Testing          | Postman                    |
| Version Control      | Git, GitHub                |

## 🏗️ Microservices Architecture

The backend is divided into six independent business services, supported by an API Gateway and Eureka Server.

### Architecture Diagram

```mermaid
flowchart TD
    A[React.js Frontend] --> B[API Gateway :8080]

    B --> C[User Service :8081]
    B --> D[DSA Service :8082]
    B --> E[Progress Service :8083]
    B --> F[Review Service :8084]
    B --> G[Leaderboard Service :8085]
    B --> H[Admin Service :8086]

    C --> I[(PostgreSQL)]
    D --> I
    E --> I
    F --> I
    G --> I
    H --> I

    J[Eureka Server :8761] -. Service Discovery .-> C
    J -. Service Discovery .-> D
    J -. Service Discovery .-> E
    J -. Service Discovery .-> F
    J -. Service Discovery .-> G
    J -. Service Discovery .-> H
```

### Microservices Breakdown

| Service             | Responsibility                                   | Port |
| ------------------- | ------------------------------------------------ | ---: |
| User Service        | User registration, authentication and management | 8081 |
| DSA Service         | DSA question management and filtering            | 8082 |
| Progress Service    | User progress tracking                           | 8083 |
| Review Service      | User reviews and feedback                        | 8084 |
| Leaderboard Service | User rankings and leaderboard management         | 8085 |
| Admin Service       | Administrative operations                        | 8086 |
| Eureka Server       | Service registration and discovery               | 8761 |
| API Gateway         | Centralized API routing                          | 8080 |

## ✨ Key Features

### 1. Microservices Architecture

- Backend functionality separated into six independent services.
- Modular service design for better maintainability.
- Independent service development and deployment.

### 2. Authentication & Security

- JWT-based authentication.
- Secure password hashing using BCrypt.
- DTO-based request and response handling.
- Protected API access.

### 3. API Gateway

- Centralized entry point for frontend API requests.
- Routes requests to the appropriate backend services.
- Simplifies communication between frontend and backend services.

### 4. Service Discovery

- Integrated Netflix Eureka Server.
- Dynamic service registration and discovery.
- Supports service identification within the microservices ecosystem.

### 5. DSA Management

- DSA question management.
- Question retrieval and filtering.
- Structured question storage using PostgreSQL.

### 6. Progress & Leaderboard

- User progress tracking.
- Leaderboard and ranking functionality.
- Review and feedback management.

## 📂 Repository Structure

Each microservice is maintained in its own GitHub repository.

| Component           | GitHub Repository                                                        |
| ------------------- | ------------------------------------------------------------------------ |
| API Gateway         | [api-gateway](https://github.com/ashish9753/api-gateway)                 |
| User Service        | [user-service](https://github.com/ashish9753/user-service)               |
| DSA Service         | [dsa-service](https://github.com/ashish9753/dsa-service)                 |
| Progress Service    | [progress-service](https://github.com/ashish9753/progress-service)       |
| Review Service      | [review-service](https://github.com/ashish9753/review-service)           |
| Leaderboard Service | [Leaderboard-Service](https://github.com/ashish9753/Leaderboard-Service) |
| Admin Service       | [Admin-Service](https://github.com/ashish9753/Admin-Service)             |
| Eureka Server       | [eureka-server](https://github.com/ashish9753/eureka-server)             |

## 🚀 Deployment & Infrastructure

The application uses Docker for containerization and Render for cloud deployment.

- Backend microservices are independently deployable.
- Environment variables are used for deployment configuration.
- PostgreSQL provides relational data persistence.
- Eureka Server handles service registration and discovery.
- API Gateway manages centralized request routing.

## ⚙️ Local Setup & Installation

### Prerequisites

Make sure you have the following installed:

- Java 21
- Maven
- Node.js and npm
- PostgreSQL
- Docker (optional)
- Git

### 1. Clone the Frontend Repository

```bash
git clone https://github.com/ashish9753/DSA-Practice-Sheet-Microservices.git
cd DSA-Practice-Sheet-Microservices
```

### 2. Configure PostgreSQL

Create a PostgreSQL database and configure the appropriate database credentials in each backend service's environment variables or application configuration.

```properties
DB_URL=jdbc:postgresql://localhost:5432/your_database
DB_USERNAME=your_username
DB_PASSWORD=your_password
```

### 3. Run Backend Services

Clone the individual microservice repositories and start the services using Maven.

```bash
mvn spring-boot:run
```

Start the infrastructure and business services using their respective configurations. Ensure Eureka Server is available before starting services that depend on service discovery.

### 4. Run the Frontend

```bash
npm install
npm run dev
```

The frontend will start on the local development server.

**Note:** Configure the frontend API base URL to point to the running API Gateway.

## 🌐 Live Demo

**Try the application:**

👉 [https://dsa-practice-sheet-frontend.onrender.com/](https://dsa-practice-sheet-frontend.onrender.com/)

## 👨‍💻 Author

**Ashish Sharma**

B.Tech – Computer Science and Engineering

Lovely Professional University

- GitHub: [@ashish9753](https://github.com/ashish9753)
- LinkedIn: [Ashish Sharma](https://www.linkedin.com/in/ashish2208/)

---

\<p align="center">
&#x20; \<strong>Built with Java, Spring Boot, React.js and Microservices Architecture ❤️\</strong>
\</p>

\<p align="center">
&#x20; ⭐ If you find this project useful, consider giving it a star!
\</p>
