# Deployment Information

## Public URL

Pending.

Railway project was created, but deployment upload is currently blocked by the Railway workspace restriction:

```text
Your workspace has been restricted. Please attach a payment method or contact support to resolve this.
```

After the workspace restriction is resolved, rerun:

```bash
cd 06-lab-complete
railway up --detach --message "Deploy fixed Day 12 agent"
railway domain
```

## Platform

Railway planned. Render is the fallback option if Railway cannot be enabled.

## Test Commands

### Health Check

```bash
curl https://YOUR-APP.railway.app/health
```

Expected: response includes `"status":"ok"`.

### Authentication Required

```bash
curl -X POST https://YOUR-APP.railway.app/ask \
  -H "Content-Type: application/json" \
  -d '{"question":"Hello"}'
```

Expected: `401 Unauthorized`.

### API Test With Authentication

```bash
curl -X POST https://YOUR-APP.railway.app/ask \
  -H "X-API-Key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"question":"Hello"}'
```

Expected: `200 OK` with an agent answer.

### Rate Limit Test

```bash
for i in {1..15}; do
  curl -X POST https://YOUR-APP.railway.app/ask \
    -H "X-API-Key: YOUR_KEY" \
    -H "Content-Type: application/json" \
    -d '{"question":"test"}'
done
```

Expected: after 10 requests/minute, the API returns `429`.

## Environment Variables Set

- `ENVIRONMENT=production`
- `DEBUG=false`
- `AGENT_API_KEY`
- `JWT_SECRET`
- `RATE_LIMIT_PER_MINUTE=10`
- `DAILY_BUDGET_USD=10.0`
- `ALLOWED_ORIGINS=*`
- `PORT` provided by Railway

## Screenshots

- `screenshots/railway-dashboard.png`
- `screenshots/service-running.png`
- `screenshots/health-check.png`
- `screenshots/api-test.png`

## Local Verification

```text
Production readiness checker: 20/20 checks passed.
Docker image: 06-lab-complete-agent:latest, 307MB.
GET http://localhost:8000/health -> 200 OK.
POST http://localhost:8000/ask without X-API-Key -> 401 Unauthorized.
POST http://localhost:8000/ask with X-API-Key -> 200 OK.
Rate limit test -> 429 after the configured request limit is reached.
```
