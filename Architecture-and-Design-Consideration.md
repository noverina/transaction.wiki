# Architecture

* I choose UUIDv6 specifically because it's more modern and database-friendly UUIDv1. UUIDv7 also include UNIX epoch timestamp part, but it doesn't guarantee alphabetical ordering
* I prefer to store all my time-based data in UTC+0 then convert them as needed to the client timezone as needed, both for simplicity and centralization sake
* The publisher, consumer, and business logic are all mixed in a single project here for simplicity sake. In a real production environment, they should be separated into a microservice each
* I assume that the Kafka publisher and consumer aren't part of the scope; they're here for demonstration purpose only so they don't have unit test coverage
* I assume the actual auth process isn't part of the scope of the project, so the /auth endpoint is for demonstration purpose only

# Logic 
* `ExchangeRateHelper` (the service that fetch exchange rate and cache it) is saved as HashMap in-memory store for simplicity sake. This cache would disappear on application restart. I assume that this service would be reused across many services, so in real production environment, I propose making a cron job to fetch rate data daily and store it in DB
* `ExchangeRateHelper` use data by Exchange Rate API (https://open.er-api.com/)
* `TransactionListDto` (the DTO returned by query) is different from `TransactionListViewDto` (the DTO returned to client) because

# Security
* This project use traditional JWT and Spring Security for auth (no auth/refresh flow, no OAuth, no cookies)
* `TransactionService` has built-in validation to deny access to another person account, e.g John Doe can only access his own transaction history and will 403 when trying to access Jane Doe's transaction
