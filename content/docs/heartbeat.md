---
title: "Heartbeat"
description: "Keep server status updated with heartbeats"
---

# Heartbeat

Send periodic heartbeats to keep your server activation active and track metrics.

## Overview

The heartbeat system provides:

- Keeps server activation active
- Updates server status in dashboard
- Tracks metrics (players, TPS, memory)
- Enables public server status display

## Endpoint

```
POST /api/heartbeat
```

## Headers

| Header | Required | Value |
|--------|----------|-------|
| `Content-Type` | Yes | `application/json` |
| `Authorization` | Yes | `Bearer API_TOKEN` |

## Request

```json
{
  "licenseKey": "MP-XXXX-XXXX-XXXX-XXXX",
  "serverId": "survival-1",
  "onlinePlayers": 50,
  "maxPlayers": 100,
  "tps": 20.0,
  "memoryUsage": 4096,
  "plugins": ["PluginA", "PluginB"],
  "motd": "A Minecraft Server",
  "version": "1.0.0",
  "minecraftVersion": "1.21"
}
```

## Response

### Success

```json
{
  "success": true,
  "message": "Heartbeat received successfully",
  "lastSeen": "2026-03-31T12:00:00.000Z"
}
```

### Error

```json
{
  "success": false,
  "error": "NO_ACTIVATION",
  "message": "Server not activated. Please validate license first."
}
```

## Implementation

### Recommended Interval

Every **5 minutes** (300 seconds).

```java
getServer().getScheduler().runTaskTimer(this, () -> {
    sendHeartbeat();
}, 0L, 5 * 60 * 20L);
```

## Tracked Data

The heartbeat tracks:

- Server uptime
- Player counts
- TPS
- Memory usage
- Installed plugins
- Last seen timestamp

## Rate Limit

- 60 requests/minute per IP
- 5 minutes interval stays well within limits

## Public Server Status

1. Go to **Admin** → **Servers**
2. Add server IP/port
3. Status displays on homepage

Shows: name, IP, online/offline, players, MOTD, version

## Error Codes

| Code | HTTP | Description |
|------|------|-------------|
| `NO_ACTIVATION` | 404 | Server not activated |
| `NOT_FOUND` | 404 | License not found |
