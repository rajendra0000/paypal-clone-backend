# 💸 PayPal Clone – Microservices Backend

A **PayPal-inspired backend system** built using **Spring Boot Microservices**, **Apache Kafka**, and **JWT-based authentication**.
This project demonstrates how modern payment platforms are designed using **scalable, event-driven architecture**.

> 🚀 This project is backend-focused and built to showcase **real-world system design**, **microservices communication**, and **secure payment flows**.

---

## 📌 Features Overview

* 🔐 JWT Authentication & Authorization
* 🌐 API Gateway (Single Entry Point)
* 🧩 Microservices Architecture
* 💼 Wallet & Balance Management
* 💸 Secure Payment Transactions
* 🔄 Event-Driven Architecture using Kafka
* 🎁 Rewards & Cashback System
* 🔔 Notification Service
* 📄 Swagger / OpenAPI Documentation
* 🐳 Docker + Kafka + Zookeeper

---


## 🔁 End-to-End Payment Flow

1. User authenticates and receives JWT token
2. Request enters through **API Gateway**
3. Wallet is debited/credited securely
4. Transaction is recorded
5. Transaction event is published to **Kafka**
6. Reward Service calculates cashback/points
7. Notification Service notifies the user

---

## 🧱 Microservices Description

### 🔐 API Gateway

* Central entry point for all client requests
* Validates JWT tokens
* Routes requests to respective services

### 👤 User Service

* User registration & login
* Password hashing & JWT generation
* User profile management

### 💼 Wallet Service

* Wallet creation per user
* Credit / Debit balance
* Hold, Capture & Release funds
* Insufficient balance handling

### 💸 Transaction Service

* Payment creation
* Transaction history retrieval
* Publishes events to Kafka

### 🎁 Reward Service

* Consumes transaction events
* Generates reward points/cashback
* Stores reward history

### 🔔 Notification Service

* Listens to Kafka events
* Stores notifications
* Fetch notifications per user

---

## 🛠️ Tech Stack

| Layer            | Technology             |
| ---------------- | ---------------------- |
| Language         | Java 17                |
| Framework        | Spring Boot 3          |
| Security         | Spring Security + JWT  |
| Gateway          | Spring Cloud Gateway   |
| Messaging        | Apache Kafka           |
| Database         | H2 (Development)       |
| API Docs         | Swagger / OpenAPI      |
| Build Tool       | Maven                  |
| Containerization | Docker, Docker Compose |

---

## ⚙️ Local Setup Guide

### ✅ Prerequisites

* Java 17+
* Maven
* Docker & Docker Compose

---

### 🐳 Start Kafka & Zookeeper

```bash
docker-compose up -d
```

Kafka will run on:

```
localhost:9092
```

---

### ▶️ Run Microservices

Run each service individually:

```bash
cd user-service
mvn spring-boot:run
```

Repeat for:

* wallet-service
* transaction-service
* reward-service
* notification-service
* api-gateway

---

## 🔍 Swagger API Documentation

| Service              | Swagger URL                                                                    |
| -------------------- | ------------------------------------------------------------------------------ |
| API Gateway          | [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html) |
| User Service         | [http://localhost:8081/swagger-ui.html](http://localhost:8081/swagger-ui.html) |
| Wallet Service       | [http://localhost:8082/swagger-ui.html](http://localhost:8082/swagger-ui.html) |
| Transaction Service  | [http://localhost:8083/swagger-ui.html](http://localhost:8083/swagger-ui.html) |
| Reward Service       | [http://localhost:8084/swagger-ui.html](http://localhost:8084/swagger-ui.html) |
| Notification Service | [http://localhost:8085/swagger-ui.html](http://localhost:8085/swagger-ui.html) |

---

## 🔐 Authentication Usage

All protected APIs require JWT token:

```
Authorization: Bearer <YOUR_JWT_TOKEN>
```

Token is generated during login via User Service.

---

## 📦 Kafka Topics

| Topic Name          | Description                     |
| ------------------- | ------------------------------- |
| transaction-events  | Broadcasts transaction creation |
| reward-events       | Handles reward generation       |
| notification-events | Sends user notifications        |

---

## 🚨 Important Notes

* H2 database is used for development/demo
* JWT secret should be externalized for production
* No frontend included (Backend-only project)
* Logging can be enhanced using Logback

---

## 🚀 Future Enhancements

* Dockerize all microservices
* Replace H2 with PostgreSQL / MySQL
* Add Redis caching
* Implement unit & integration tests
* Rate limiting & circuit breakers
* Kubernetes deployment
* Email / Push notifications
* Frontend (React / Mobile)

---

## 🧠 What This Project Demonstrates

* Real-world payment system design
* Microservices communication
* Event-driven architecture using Kafka
* Secure authentication with JWT
* Scalable backend design principles

---

## 👤 Author

**Rajendra Singh Rao**
Backend Developer | Java | Spring Boot | Microservices

📧 Email: [rajendrasinghrao004@gmail.com](mailto:rajendrasinghrao004@gmail.com)
🔗 LinkedIn: [https://www.linkedin.com/in/rajendra-singh-rao](https://www.linkedin.com/in/rajendra-singh-rao)

---

## ⭐ Final Note

This project is built for **learning, interviews, and real-world backend exposure**.

If you find this useful:

* ⭐ Star the repository
* 🍴 Fork and extend
* 💬 Share feedback

Happy Coding 🚀
