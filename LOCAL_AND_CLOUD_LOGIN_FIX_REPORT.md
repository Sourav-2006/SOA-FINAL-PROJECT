# Local & Cloud Login Fix Report

## 1. Why local frontend login may fail
1. Separate databases: the local Auth Service database is independent of the deployed cloud database.
2. Backend restart required: changes to the data initializer are applied locally only after restarting the Auth Service.
3. Demo account seeding: if demo accounts are seeded only when the user table is empty, existing users can prevent those accounts from being created. Idempotent username checks can avoid that behavior.

## 2. Files changed
The original report referenced changes to `backend/auth-service/src/main/java/com/klu/auth/config/DataInitializer.java` to make account seeding idempotent. The backend source file itself was not included in the uploaded archive.

## 3. API URLs (local vs cloud)
- Local frontend: when `VITE_API_URL` is unset, the Vite development proxy should target the local API Gateway.
- Cloud frontend: configure `VITE_API_URL` in the hosting provider's project settings to point to the deployed API Gateway.

## 4. Local verification
1. Start Eureka Server, Auth Service, and API Gateway.
2. Start the frontend from the `frontend` directory using `npm run dev`.
3. Open the local login page and sign in with an account configured in your own local database.

**Security note:** Original demo usernames, passwords, student identifiers, and local machine paths have been removed from this published report. Use test credentials stored locally; never commit passwords, API keys, JWT secrets, or personal identifiers.
