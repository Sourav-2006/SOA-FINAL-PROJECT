# Final Execution & SOA Demonstration Guide

## Part 1: Local load balancing in Spring Tool Suite

Start services in this order:
1. Eureka Server (8761).
2. Auth Service (8081).
3. Knowledge Service instance 1 with profile `instance1` (8083).
4. Knowledge Service instance 2 with profile `instance2` (8084).
5. API Gateway (8080).

In STS, run each project as a Spring Boot App. For the two Knowledge Service instances, use separate Run Configurations and set the program arguments to `--spring.profiles.active=instance1` and `--spring.profiles.active=instance2`.

Open `http://localhost:8761` and confirm that `KNOWLEDGE-SERVICE` has two UP instances on ports 8083 and 8084.

Authenticate through the API Gateway using a test account configured in your own local environment. Send repeated GET requests to `http://localhost:8080/api/content` with the returned bearer token. Check both service consoles for request logs showing traffic handled by both ports.

## Part 2: Cloud service verification
Open your deployed Eureka dashboard and verify that the API Gateway, Auth, Knowledge, Usage, and Access services are registered. If a free-tier service has spun down, request its health endpoint and allow time for it to start before refreshing Eureka.

## Part 3: SOA demonstration checklist
- Show the local Eureka dashboard with two Knowledge Service instances.
- Show both service consoles processing requests.
- Show the cloud Eureka dashboard with registered services.
- Show the frontend login, dashboard, and CRUD functionality.

## Explanation for the reviewer
“Our architecture uses Eureka Server for service discovery and Spring Cloud API Gateway as the single entry point. The API Gateway routes protected requests to registered services. Two Knowledge Service instances run under the same service name, and Spring Cloud LoadBalancer distributes requests between them.”
