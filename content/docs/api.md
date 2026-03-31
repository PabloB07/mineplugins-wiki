---
title: "API Reference"
description: "MinePlugins API endpoints"
---

# API Reference

All API endpoints require Bearer authentication.

## Endpoints

### Validate License

```
POST /api/validate
```

Request:
```json
{
  "license": "MP-XXXX-XXXX-XXXX-XXXX",
  "pluginId": "my-plugin",
  "serverId": "survival-1",
  "version": "1.0.0",
  "minecraftVersion": "1.21",
  "serverName": "My Server",
  "serverPort": 25565,
  "motd": "Server MOTD",
  "onlineMode": true,
  "maxPlayers": 100,
  "onlinePlayers": 50,
  "plugins": ["PluginA"]
}
```

Success Response:
```json
{
  "valid": true,
  "result": "VALID",
  "productName": "My Plugin",
  "productSlug": "my-plugin",
  "expiresAt": "2026-12-31T23:59:59.000Z",
  "expiresIn": 86400,
  "maxActivations": 1,
  "currentActivations": 1,
  "status": "ACTIVE"
}
```

### Heartbeat

```
POST /api/heartbeat
```

Request:
```json
{
  "licenseKey": "MP-XXXX-XXXX-XXXX-XXXX",
  "serverId": "survival-1",
  "onlinePlayers": 50,
  "maxPlayers": 100,
  "tps": 20.0,
  "memoryUsage": 4096,
  "motd": "Server MOTD"
}
```

Response:
```json
{
  "success": true,
  "message": "Heartbeat received successfully",
  "lastSeen": "2026-03-31T12:00:00.000Z"
}
```

### Get Licenses

```
GET /api/licenses
```

Response:
```json
{
  "licenses": [
    {
      "id": "lic_xxxxx",
      "licenseKey": "MP-XXXX",
      "status": "ACTIVE",
      "product": { "name": "My Plugin" },
      "maxActivations": 1,
      "expiresAt": "2026-12-31T23:59:59.000Z"
    }
  ]
}
```

### Get License Details

```
GET /api/licenses/{id}
```

### Deactivate Server

```
POST /api/licenses/{id}/deactivate
```

Request:
```json
{
  "serverId": "server-identifier"
}
```

### Reactivate Server

```
POST /api/licenses/{id}/activate
```

### Public Servers

```
GET /api/public/servers
```

Response:
```json
{
  "servers": [
    {
      "id": "srv_xxxxx",
      "name": "Survival",
      "ip": "play.example.com",
      "port": 25565,
      "isOnline": true,
      "players": { "online": 50, "max": 100 },
      "version": "1.21",
      "motd": "Welcome!"
    }
  ]
}
```

## Error Codes

| Code | HTTP | Description |
|------|------|-------------|
| `UNAUTHORIZED` | 401 | Invalid API key |
| `NOT_FOUND` | 404 | License not found |
| `EXPIRED` | 410 | License expired |
| `REVOKED` | 403 | License revoked |
| `MAX_ACTIVATIONS` | 403 | Max activations reached |
| `HARDWARE_LINKED` | 403 | Linked to different hardware |
