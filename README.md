Operation: Secure Core — Week 2
Assignment: The Broken Container
Course: Cybersecurity, AI & Security+ — Cohort 3
Track: Laptop Track
Project: The Broken Container
Student: EILENBALULU IKE CYRIL
Date: 26 December 2026

1. Assignment Summary
The objective was to start a healthy Medusa application stack, troubleshoot a supplied broken Docker Compose configuration, identify configuration problems through Docker output and logs, and create and test one additional controlled configuration break.

The stack contains three services:

Medusa: E-commerce backend and API.
PostgreSQL: Relational database used for persistent application data.
Redis: In-memory service used for caching and other application operations.
2. Part A — Healthy Stack
The original healthy stack was started and inspected successfully.

Commands used:

sudo docker compose pull
sudo docker compose up -d
sudo docker compose ps
sudo docker compose logs --tail 20 medusa
curl -i http://localhost:9000/health
The services started successfully, and the Medusa health endpoint returned HTTP 200 OK.

Security Observation
PostgreSQL and Redis ports were published on the host. In production, these services should be restricted to trusted systems to reduce unnecessary network exposure.

3. Part B — Troubleshooting Results
Problem 1: Undefined volume
Cause: postgres_data was referenced but not declared at the top level.
Fix: Added a top-level volumes declaration.
Result: Docker Compose configuration validation succeeded.
Problem 2: Database authentication failure
Cause: PostgreSQL used postgres while the Medusa DATABASE_URL used postgres123.
Fix: Changed the DATABASE_URL password to match PostgreSQL.
Result: Database migrations completed successfully.
Problem 3: Incorrect port mapping
Cause: Host port 9000 was mapped to container port 9001, while Medusa listened on port 9000.
Fix: Changed 9000:9001 to 9000:9000.
Result: The health endpoint returned HTTP 200 OK.
4. Part C — Create, Test and Fix a Deliberate Break
Deliberate break
I modified the Medusa service dependency on Redis from service_started to service_healthy. However, the Redis service did not have a healthcheck configured.

Prediction
I predicted that Docker Compose would be unable to start the dependent Medusa service because Redis had no healthcheck configured.

Actual result
The initial configuration validation passed. However, when I attempted to start the stack, Docker returned:

dependency failed to start: container week2-partc-redis-1 has no healthcheck configured

Redis started, PostgreSQL became healthy, but the dependency requirement prevented the application from starting.

Additional troubleshooting
The first startup attempt also exposed container-name conflicts because the Part B containers were still running. I resolved this by removing the explicit container_name declarations from the Part C experiment file and using a separate Compose project name (week2-partc) to isolate its containers, network and volume.

Correction
I created a separate file named docker-compose.myfix.yml and changed the Redis dependency back to:

condition: service_started

I retained the PostgreSQL dependency on service_healthy.

Verification
The corrected stack started successfully. PostgreSQL reported healthy, all three containers were running, and the Medusa health endpoint returned HTTP 200 OK with the response OK.

Learning outcome
I learned that docker compose config validates the Compose configuration but does not guarantee that service dependencies can start successfully. I also learned that service_healthy requires a healthcheck on the dependent service, while service_started only waits for the container to start and does not guarantee application readiness.

5. AI Prompt Journal
I used AI assistance to understand Docker Compose errors, interpret service logs, and troubleshoot one configuration problem at a time. I verified suggested corrections against my terminal output before applying them.

6. Reflection
This assignment helped me understand how Docker Compose coordinates multiple services in an application environment. I learned that a container starting does not necessarily mean the application is fully operational. Medusa initially experienced a database authentication problem and an incorrect port mapping. By examining logs, checking container status, and testing the health endpoint, I was able to identify and correct these problems.

I also learned the importance of validating configuration files before restarting services and changing one item at a time. The practical improved my confidence using Docker Compose, Nano, and Linux terminal commands. It also reinforced the importance of protecting database and cache services from unnecessary network exposure. Overall, this exercise improved my troubleshooting skills and my understanding of how application, database, and cache services work together.

7. Evidence
Screenshots are stored in the screenshots folder and include:

Environment and version checks.
Healthy stack startup and status.
Broken configuration errors.
Troubleshooting corrections.
Successful HTTP 200 health response.
Part C deliberate break, prediction, actual result and correction.
Fixed stack container status and health verification.
