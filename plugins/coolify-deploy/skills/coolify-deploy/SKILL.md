---
name: coolify-deploy
description: Deploy services to Coolify via API. Use when you need to create, manage, or troubleshoot services and applications on Coolify.
allowed-tools: Bash(curl *), Bash(jq *), Bash(sleep *), Bash(source *), Read
---

# Coolify API - Service Deployment Guide

## Mandatory Rules Before Delivering

1. **ALWAYS test the URL with curl before delivering** - Never deliver a URL without confirming it is working:
   ```bash
   curl -s -o /dev/null -w "%{http_code}" --max-time 15 "https://app.domain.com"
   # Must return 200
   ```

2. **Use friendly domains WITHOUT ports** - Never deliver URLs with ports (e.g.: `:5678`). Use clean subdomains like `https://n8n.domain.com`.

3. **If there are issues, check the logs** - Use the deployments endpoint to diagnose:
   ```bash
   curl -s "$COOLIFY_URL/api/v1/deployments/{deployment_uuid}" \
     -H "Authorization: Bearer $COOLIFY_API_KEY"
   ```

---

## Configuration

Credentials are stored in the `.env` file:
- `COOLIFY_URL` - Coolify base URL
- `COOLIFY_API_KEY` - API authentication token

## Authentication

All requests must include these headers:
```bash
-H "Authorization: Bearer $COOLIFY_API_KEY"
-H "Accept: application/json"
-H "Content-Type: application/json"
```

---

## Step-by-Step Guide to Deploy a New Service

### 1. Verify API Connection

**Endpoint:** `GET /api/v1/version`

```bash
curl -s -X GET "$COOLIFY_URL/api/v1/version" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

**Expected response:** Coolify version (e.g.: `4.0.0-beta.462`)

---

### 2. List Available Servers

**Endpoint:** `GET /api/v1/servers`

```bash
curl -s -X GET "$COOLIFY_URL/api/v1/servers" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

**Goal:** Get the `uuid` of the server where the service will be deployed.

**Important fields in the response:**
- `uuid` - Server UUID (required to create services)
- `name` - Server name
- `is_reachable` - Whether the server is reachable
- `is_usable` - Whether the server is usable

---

### 3. Create a New Project (Optional)

**Endpoint:** `POST /api/v1/projects`

```bash
curl -s -X POST "$COOLIFY_URL/api/v1/projects" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Project Name",
    "description": "Project description"
  }'
```

**Response:**
```json
{
  "uuid": "pow88kw0gk80ooko8skgg0os"
}
```

**Save:** The returned `uuid` will be used to create services.

---

### 4. Check Project Environment

**Endpoint:** `GET /api/v1/projects/{project_uuid}`

```bash
curl -s -X GET "$COOLIFY_URL/api/v1/projects/{project_uuid}" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

**Goal:** Confirm the environment name (usually `production`).

---

### 5. Create the Service (One-Click)

**Endpoint:** `POST /api/v1/services`

```bash
curl -s -X POST "$COOLIFY_URL/api/v1/services" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "type": "uptime-kuma",
    "name": "Service Name",
    "description": "Service description",
    "project_uuid": "PROJECT_UUID",
    "server_uuid": "SERVER_UUID",
    "environment_name": "production",
    "urls": [{"name": "uptime-kuma", "url": "https://uptime.your-domain.com"}],
    "force_domain_override": true,
    "instant_deploy": true
  }'
```

**Parameters:**
| Parameter | Required | Description |
|-----------|----------|-------------|
| `type` | Yes | Service type (e.g.: `uptime-kuma`, `postgres`, `redis`) |
| `name` | Yes | Service name |
| `description` | No | Service description |
| `project_uuid` | Yes | Project UUID |
| `server_uuid` | Yes | Server UUID |
| `environment_name` | Yes | Environment name (`production`) |
| `urls` | No | Array of `{name, url}` for custom domains |
| `force_domain_override` | No | `true` to force the custom domain |
| `instant_deploy` | No | `true` to start automatically |

**IMPORTANT:** The `name` inside `urls` must match the application name in the service (e.g.: `uptime-kuma`, `n8n`). The `url` must be complete with `https://` and WITHOUT a port.

---

### 6. Check Service Status

**Endpoint:** `GET /api/v1/services/{service_uuid}`

```bash
curl -s -X GET "$COOLIFY_URL/api/v1/services/{service_uuid}" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

**Possible statuses:**
- `starting:unhealthy` - Starting (wait)
- `running:healthy` - Running and healthy
- `exited` - Stopped
- `running:unhealthy` - Running but with issues

---

### 7. Start/Stop/Restart Service

**Start:** `POST /api/v1/services/{service_uuid}/start`
**Stop:** `POST /api/v1/services/{service_uuid}/stop`
**Restart:** `POST /api/v1/services/{service_uuid}/restart`

```bash
curl -s -X POST "$COOLIFY_URL/api/v1/services/{service_uuid}/start" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

---

## Useful Query Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/version` | GET | Coolify version |
| `/api/v1/teams` | GET | List teams |
| `/api/v1/servers` | GET | List servers |
| `/api/v1/projects` | GET | List projects |
| `/api/v1/services` | GET | List all services |
| `/api/v1/applications` | GET | List applications |
| `/api/v1/applications/{uuid}` | GET | Application details |
| `/api/v1/applications/{uuid}/logs` | GET | Application logs (if running) |
| `/api/v1/applications/dockerimage` | POST | Create Docker application with custom domain |
| `/api/v1/databases` | GET | List databases |
| `/api/v1/projects/{uuid}` | GET | Project details |
| `/api/v1/services/{uuid}` | GET | Service details |
| `/api/v1/services/{uuid}/envs` | GET | Service environment variables |
| `/api/v1/deployments/{uuid}` | GET | Deployment logs and status |

---

## Tips and Best Practices

### Do

1. **Always check the connection first** - Use `/api/v1/version` to ensure the API is accessible.
2. **Get UUIDs before creating services** - List servers and projects to obtain the required UUIDs.
3. **Use dockerimage application for custom domains** - One-click services do not allow changing the domain.
4. **Wait for the service to initialize** - The status goes through `starting:unhealthy` before `running:healthy`. Wait 30-60 seconds.
5. **Check the environment** - New projects automatically create a `production` environment.
6. **Save the returned UUIDs** - They will be needed for future operations.
7. **ALWAYS test the URL with curl before delivering** - Confirm HTTP 200.
8. **Check logs if there are issues** - Use `/api/v1/deployments/{uuid}` for diagnostics.

### Don't

1. **DO NOT deliver a URL without testing with curl** - Always confirm HTTP 200 before delivering to the user.
2. **DO NOT deliver URLs with ports** - Use dockerimage application to have clean domains like `https://app.domain.com`.
3. **DO NOT forget `urls` and `force_domain_override`** - Use these parameters when creating the service for custom domains.
4. **DO NOT try to fetch `destination_uuid`** - The endpoint `/api/v1/destinations` does not exist. Coolify resolves it automatically.
5. **DO NOT use non-existent endpoints** - Some endpoints from the documentation may not be available. Test first.
6. **DO NOT assume the service is ready immediately** - Always check the status after creation.
7. **DO NOT forget the `Content-Type: application/json` header** - POST/PUT requests require this header.
8. **DO NOT create unnecessary projects** - Check if a suitable project already exists before creating a new one.
9. **DO NOT ignore `exited` status** - If a service shows `exited` after creation, use the `/start` endpoint to start it.

---

## Custom Domain on One-Click Services

**You can set a custom domain at creation time** using the `urls` and `force_domain_override` parameters:

```bash
curl -s -X POST "$COOLIFY_URL/api/v1/services" \
  -d '{
    "type": "uptime-kuma",
    "urls": [{"name": "uptime-kuma", "url": "https://uptime.your-domain.com"}],
    "force_domain_override": true,
    ...
  }'
```

**Notes:**
- The `name` in `urls` must match the application name in the service (e.g.: `uptime-kuma`, `n8n`)
- The `url` must be complete with `https://` and WITHOUT a port
- **It is not possible to change the FQDN via API after creation** - only at creation time

**Alternative:** If you need more control, use **Docker Image application**.

### Create Application with Custom Domain

**Endpoint:** `POST /api/v1/applications/dockerimage`

```bash
curl -s -X POST "$COOLIFY_URL/api/v1/applications/dockerimage" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json" \
  -H "Content-Type: application/json" \
  -d '{
    "project_uuid": "PROJECT_UUID",
    "server_uuid": "SERVER_UUID",
    "environment_name": "production",
    "docker_registry_image_name": "n8nio/n8n",
    "docker_registry_image_tag": "latest",
    "name": "n8n",
    "description": "n8n workflow automation",
    "domains": "https://n8n.your-domain.com",
    "ports_exposes": "5678",
    "instant_deploy": false
  }'
```

**Important parameters:**
| Parameter | Description |
|-----------|-------------|
| `docker_registry_image_name` | Docker image (e.g.: `n8nio/n8n`, `postgres`) |
| `docker_registry_image_tag` | Image tag (e.g.: `latest`, `2.6.3`) |
| `domains` | Full URL with https and WITHOUT a port |
| `ports_exposes` | Internal container port |

**After creating, start the deploy:**
```bash
curl -s -X POST "$COOLIFY_URL/api/v1/applications/{app_uuid}/start" \
  -H "Authorization: Bearer $COOLIFY_API_KEY"
```

---

## Available Service Types (One-Click)

Common types:
- `uptime-kuma` - Uptime monitoring
- `postgres` - PostgreSQL
- `mysql` - MySQL
- `redis` - Redis
- `mongodb` - MongoDB
- `minio` - MinIO (S3 compatible)
- `n8n` - Automation
- `gitea` - Git server
- `ghost` - Blog
- `wordpress` - WordPress

For the full list, check the Coolify documentation.

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `401 Unauthorized` | Check if the token is correct |
| `404 Not found` | Endpoint does not exist or invalid UUID |
| Service does not start | Use the `/start` endpoint manually |
| Persistent `unhealthy` status | Check logs in the Coolify dashboard |
| `destination_uuid` required | Ignore - not needed in practice |
| URL with port does not work | Create as dockerimage application with port-free domain |
| `exited:unhealthy` status | Check deployment logs and use `/restart` |
| `running:unknown` status | Wait for healthcheck to complete (normal) |
| Need to change service domain | Delete and recreate as dockerimage application |
| `Application is not running` when fetching logs | Container stopped - check deployment logs |

### Check Problem Logs

```bash
# 1. Get the deployment UUID from the /start or /restart response
# 2. Query deployment logs
curl -s "$COOLIFY_URL/api/v1/deployments/{deployment_uuid}" \
  -H "Authorization: Bearer $COOLIFY_API_KEY" \
  -H "Accept: application/json"
```

---

## References

- [Official API Documentation](https://coolify.io/docs/api-reference/api/)
- [Authorization](https://coolify.io/docs/api-reference/authorization)
