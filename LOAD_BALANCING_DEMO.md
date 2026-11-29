# Live Load Balancing Demonstration Guide

This guide demonstrates client-side load balancing using Eureka Server, Spring Cloud API Gateway (`lb://knowledge-service`), and two Knowledge Service instances.

## Architecture
1. Eureka Server (8761): service registry.
2. Auth Service (8081): issues JWT tokens.
3. API Gateway (8080): routes `/api/content/**` to `lb://knowledge-service`.
4. Knowledge Service instance 1 (8083): profile `instance1`.
5. Knowledge Service instance 2 (8084): profile `instance2`.

## Start services
Start Eureka, Auth, both Knowledge Service instances, and finally the API Gateway. Example commands:

```powershell
cd backend/eureka-server
mvn spring-boot:run
```

```powershell
cd backend/auth-service
mvn spring-boot:run
```

Run the two Knowledge Service instances in separate terminals:

```powershell
cd backend/knowledge-service
mvn spring-boot:run -Dspring-boot.run.profiles=instance1
mvn spring-boot:run -Dspring-boot.run.profiles=instance2
```

Start the API Gateway:

```powershell
cd backend/api-gateway
mvn spring-boot:run
```

Stop any other local services using ports 8083 or 8084 before starting the two instances.

## Verify Eureka
Open `http://localhost:8761` and confirm that `KNOWLEDGE-SERVICE` shows two healthy instances: ports 8083 and 8084.

## Test through the gateway
Obtain a JWT using your own configured test account. Do not put real credentials or tokens in source files. Send repeated authenticated GET requests to `http://localhost:8080/api/content` and inspect both Knowledge Service consoles. Requests should be distributed across the two registered instances by Spring Cloud LoadBalancer.
