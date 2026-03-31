---
title: "License Validation"
description: "How license validation works with hardware binding"
---

# License Validation

The plugin validates the license automatically when the server starts.

## Flow

```
1. Server starts → Plugin calls /api/validate
2. Panel checks: license exists, active, not expired
3. Hardware check: is hardware already linked?
4. Valid → Server runs normally
5. Invalid → Server shuts down
```

## Request Sent

```java
// MinePluginsLicenseCheck sends:
{
  "license": "MP-XXXX-XXXX-XXXX-XXXX",
  "serverId": "survival-1",
  "version": "Paper 1.21.4",
  "serverName": "Survival Server",
  "minecraftVersion": "1.21.4",
  "onlineMode": true,
  "maxPlayers": 100,
  "onlinePlayers": 50
}
```

### Fields

| Field | Description |
|-------|-------------|
| `license` | License key |
| `serverId` | Unique server identifier |
| `version` | Server version |
| `serverName` | Server MOTD/name |
| `minecraftVersion` | Minecraft version |
| `onlineMode` | Online mode status |
| `maxPlayers` | Max players |
| `onlinePlayers` | Current players |

## Hardware Binding

Each license is tied to the first server's hardware. This prevents:

- Copying plugin to multiple servers
- License sharing

The hardware hash is generated from:

- MAC address
- OS name, arch, version
- User name, home

## Success Response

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

## Error Responses

### NOT_FOUND
```json
{
  "valid": false,
  "error": "NOT_FOUND",
  "message": "License not found",
  "hint": "Please check your license key and try again."
}
```

### EXPIRED
```json
{
  "valid": false,
  "error": "EXPIRED",
  "message": "This license has expired",
  "hint": "Your license has expired. Renew it to continue using the plugin."
}
```

### MAX_ACTIVATIONS
```json
{
  "valid": false,
  "error": "MAX_ACTIVATIONS",
  "message": "Maximum activations (1) reached",
  "hint": "You have reached the maximum number of server activations."
}
```

### HARDWARE_LINKED
```json
{
  "valid": false,
  "error": "HARDWARE_LINKED",
  "message": "This license is already activated on another server with different hardware",
  "hint": "This license is already activated on another server. Deactivate the other server first."
}
```

### REVOKED
```json
{
  "valid": false,
  "error": "REVOKED",
  "message": "This license has been revoked",
  "hint": "Contact support for assistance."
}
```

## Error Codes

| Code | HTTP | Description |
|------|------|-------------|
| `NOT_FOUND` | 404 | License not found |
| `WRONG_PLUGIN` | 403 | License for different plugin |
| `EXPIRED` | 410 | License expired |
| `REVOKED` | 403 | License revoked |
| `MAX_ACTIVATIONS` | 403 | Max activations reached |
| `HARDWARE_LINKED` | 403 | Linked to different hardware |
| `INTERNAL_ERROR` | 500 | Server error |

## Handling in Code

```java
validateLicense().thenAccept(result -> {
    if (result.isValid()) {
        // License valid - plugin runs
        getLogger().info("✓ License is valid!");
    } else {
        // License invalid - disable plugin
        getLogger().severe("✗ License validation failed!");
        getLogger().severe("Error: " + result.getError());
        getServer().getPluginManager().disablePlugin(this);
    }
});
```
