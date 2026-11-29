# Deployment Guide — Digital Knowledge Platform

This guide explains deployment of the Digital Knowledge Platform to Render (backend microservices) and Vercel (React frontend).

## Architecture
- Vercel hosts the React frontend.
- Render hosts the API Gateway and backend microservices.
- Eureka provides service discovery.
- Auth, Knowledge, Access, and Usage services communicate through the gateway and service registry.

## Environment variables

| Service | Variable | Purpose |
|---|---|---|
| All services | PORT | Server listening port (Render assigns this in the cloud) |
| API Gateway and backend services | EUREKA_SERVER_URL | Eureka registry URL |
| API Gateway and backend services | JWT_SECRET | Shared secret used for JWT signing/verification |
| Frontend | VITE_API_URL | Deployed API Gateway base URL |

Use a strong, randomly generated JWT secret in deployment settings. Never commit real secrets or credentials to Git.

## Backend deployment on Render
Deploy in this order:
1. Eureka Server
2. Auth, Knowledge, Access, and Usage services
3. API Gateway

For each service, select its corresponding Dockerfile under `backend/<service>/Dockerfile` and use `backend` as the build context. Configure `EUREKA_SERVER_URL` to your deployed Eureka URL. Configure the same strong `JWT_SECRET` for services that validate tokens.

## Frontend deployment on Vercel
1. Import this GitHub repository into Vercel.
2. Select Vite as the framework.
3. Set the root directory to `frontend`.
4. Set build command to `npm run build` and output directory to `dist`.
5. Set `VITE_API_URL` to the deployed API Gateway URL (without a trailing slash).

## Local development
From the repository root, run `npm install` in `frontend`, then `npm run dev`. Configure backend services separately and ensure the frontend proxy targets the local API Gateway.
