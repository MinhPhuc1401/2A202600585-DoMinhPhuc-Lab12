# Day 12 Lab - Mission Answers

## Part 1: Localhost vs Production

### Exercise 1.1: Anti-patterns found

1. Secrets are hardcoded in source code, including a fake OpenAI key and database URL.
2. Sensitive values are printed in logs, which can leak credentials.
3. Runtime config is hardcoded instead of loaded from environment variables.
4. The app binds to `localhost`, which is not suitable for cloud containers.
5. The port is fixed to `8000` instead of using the platform-provided `PORT`.
6. Debug reload is enabled in the runtime entrypoint.
7. There is no health check endpoint for container or platform monitoring.
8. There is no graceful shutdown handling for container termination.

### Exercise 1.3: Comparison table

| Feature | Develop | Production | Why Important? |
|---------|---------|------------|----------------|
| Config | Hardcoded values | Environment variables | Cloud platforms inject config at runtime and secrets must not be committed. |
| Secrets | Stored and logged in code | Loaded from env and not printed | Prevents accidental secret leakage through GitHub or logs. |
| Host/port | `localhost:8000` | `0.0.0.0` and `PORT` env var | Containers must listen on all interfaces and use the platform port. |
| Health check | Missing | `/health` endpoint | Lets Docker/cloud platforms detect unhealthy containers. |
| Readiness | Missing | `/ready` endpoint | Lets traffic be routed only after startup dependencies are ready. |
| Logging | `print()` debug logs | Structured JSON logs | Easier to search, aggregate, and monitor in production. |
| Shutdown | Abrupt stop | SIGTERM/graceful shutdown | Allows in-flight requests to finish during deploys or restarts. |

## Part 2: Docker

### Exercise 2.1: Dockerfile questions

1. Base image: `python:3.11` in the basic Dockerfile.
2. Working directory: `/app`.
3. `requirements.txt` is copied before app code to use Docker layer caching, so dependency installation is reused when only code changes.
4. `CMD` provides the default command for the container and can be overridden at run time. `ENTRYPOINT` defines the executable behavior of the container and is usually harder to override.

### Exercise 2.3: Image size comparison

- Develop: not completed locally because building the full `python:3.11` image timed out on this machine.
- Final production image: `06-lab-complete-agent:latest` is `307MB`.
- Difference: the production image stays below the 500MB requirement because the runtime stage uses `python:3.11-slim`, excludes build tools, and copies only installed packages plus app code.

### Exercise 2.4: Docker Compose stack

The final stack starts the `agent` service and a `redis` service. The agent receives HTTP requests and uses Redis as shared external state so multiple instances can scale without relying on per-process memory.

## Part 3: Cloud Deployment

### Exercise 3.1: Railway deployment

- URL: TODO after Railway deploy
- Screenshot: `screenshots/railway-dashboard.png`

Railway is selected because this lab already includes `railway.toml`, Dockerfile-based build support, automatic HTTPS domains, environment variables, and health checks.

## Part 4: API Security

### Exercise 4.1: API Key authentication

The final app checks the `X-API-Key` header in `verify_api_key`. If the key is missing or does not match `AGENT_API_KEY`, the API returns `401`. Key rotation is done by changing `AGENT_API_KEY` in the deployment environment and redeploying/restarting the service.

Local test result:

```text
POST /ask without X-API-Key -> 401 Unauthorized
POST /ask with X-API-Key: local-test-key-123 -> 200 OK
```

### Exercise 4.2: JWT authentication

The production examples show JWT as an advanced option for bearer-token auth. The final submitted app uses API-key authentication for `/ask` and `/metrics`, which satisfies the required API security gate for the lab.

### Exercise 4.3: Rate limiting

The final app uses a sliding-window style limiter backed by request timestamps. The configured limit for submission is `RATE_LIMIT_PER_MINUTE=10`. After the bucket reaches the limit, the app returns `429` with `Retry-After: 60`.

Local rate-limit test result:

```text
1: 200
2: 200
3: 200
4: 200
5: 200
6: 200
7: 200
8: 200
9: 200
10: 429
11: 429
12: 429
```

### Exercise 4.4: Cost guard implementation

The app estimates input and output token cost, records usage, and rejects requests when the configured budget is exhausted. For submission, the configured budget is `DAILY_BUDGET_USD=10.0`. A stricter production version should track monthly per-user budget in Redis with keys like `budget:{user_id}:{YYYY-MM}`.

## Part 5: Scaling & Reliability

### Exercise 5.1: Health checks

The final app implements:

- `GET /health`: liveness endpoint returning status, version, environment, uptime, request count, and LLM mode.
- `GET /ready`: readiness endpoint returning `200` only after startup completes.

### Exercise 5.2: Graceful shutdown

The app uses FastAPI lifespan hooks and SIGTERM handling. During shutdown it marks readiness as false and logs the shutdown event. Uvicorn is configured with graceful shutdown timeout in local execution.

### Exercise 5.3: Stateless design

Production state should be stored outside process memory, typically Redis. The final Docker Compose config includes Redis and passes `REDIS_URL` to the agent. This allows multiple agent instances to share state instead of relying on local memory.

### Exercise 5.4: Load balancing

The scaling example uses Docker Compose with multiple `agent` replicas behind a load balancer such as Nginx. If one instance fails, traffic can continue through healthy instances.

### Exercise 5.5: Test stateless

The expected stateless test is:

1. Create state through one request.
2. Stop or kill one app instance.
3. Send another request.
4. Verify state is still available because it lives in Redis, not in a single process.

## Part 6: Final Project

The final project is implemented in `06-lab-complete`. Readiness check result:

```text
Result: 20/20 checks passed (100%)
PRODUCTION READY
```

Final manual test outputs and public URL will be added after deployment.

Local Docker verification:

```text
GET /health -> 200 OK
environment -> production
Docker image size -> 307MB
```
