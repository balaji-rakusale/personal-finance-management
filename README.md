# Personal Finance Management Microservices

## Overview
This repository provides a **comprehensive overview** of the Personal Finance Management (PFM) microservices project.  

The system enables users to:

- Create and manage users  
- Set budgets per category  
- Track expenses  
- Receive notifications when budgets are exceeded  

This project follows a **simple synchronous microservices architecture** using Spring Boot, H2 in-memory databases, and REST APIs.  

---

## Architecture

The system consists of **4 microservices**:

1. **User Service** – Manages user data (CRUD)  
2. **Budget Service** – Handles budget creation, retrieval, and updates  
3. **Expense Service** – Tracks expenses and triggers notifications  
4. **Notification Service** – Sends notifications when budgets are exceeded  

**Synchronous Communication Flow:**
 Expense Service --> Budget Service (GET budget)
 Expense Service --> Notification Service (POST notification if exceeded)

Each service uses **Spring Data JPA** for data access and **H2 in-memory DB** for persistence.  

---

## Repositories, Swagger, and Postman

| Service | Description | Repository Link | Swagger UI | Postman Collection |
|---------|------------|----------------|------------|------------------|
| User Service | CRUD for users | [user-service](https://github.com/balaji-rakusale/user-service) | http://localhost:8080/swagger-ui/index.html | optimuminfosystem_pfm.postman_collection.json |
| Budget Service | CRUD for budgets | [budget-service](https://github.com/balaji-rakusale/budget-service) | http://localhost:8081/swagger-ui/index.html | optimuminfosystem_pfm.postman_collection.json |
| Expense Service | Manage expenses & trigger notifications | [expense-service](https://github.com/balaji-rakusale/expense-service) | http://localhost:8082/swagger-ui/index.html | optimuminfosystem_pfm.postman_collection.json |
| Notification Service | Manage notifications | [notification-service](https://github.com/balaji-rakusale/notification-service) | http://localhost:8083/swagger-ui/index.html | optimuminfosystem_pfm.postman_collection.json |


## Implementation Notes
 - The project currently uses a synchronous REST-based approach.
 - Notifications are triggered immediately when an expense exceeds a budget.
 - H2 in-memory databases are used for simplicity and rapid testing.
 - All CRUD operations for users, budgets, expenses, and notifications are exposed via REST APIs.

## Possible Improvements / Future Enhancements
   - Move notifications to an event-driven architecture using RabbitMQ or Kafka.
   - Implement service discovery using Eureka for scalability.
   - Add Resilience4j for fault tolerance, retries, and rate limiting.
   - Add authentication and authorization for secure API access.
   - Use Docker and Docker Compose for containerized deployments.
   - Persist data to a production-ready database instead of H2.
   - Add centralized logging and monitoring with ELK/Prometheus.
   - Include unit and integration tests for all services.
   - Consider async communication between services for better scalability.
   
## Notes
  - This repository acts as a single dashboard for all microservices.
  - Each service is independent and can be started individually.
  - The synchronous approach is chosen for simplicity due to time constraints.
  - Future versions can include event-driven notifications, better resiliency, and cloud-ready deployment.


---
This README serves as the main documentation for the project, providing links, instructions, and architecture overview for easy reference.
This single README includes:  

- Overview & architecture  
- All 4 services with repo, Swagger, Postman links  
- Running instructions  
- Notes and improvement suggestions  
- Clean formatting with bold numbers and headers  



   
