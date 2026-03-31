---
title: "Activation Management"
description: "Manage server activations from the panel"
---

# Activation Management

Manage which servers can use your license from the panel dashboard.

## What is an Activation?

An activation links a license to a specific server. Each license has a `maxActivations` limit.

## View Activations

1. Login to the panel
2. Go to **Licenses**
3. Select your license
4. View **Activations** tab

Shows:

- Server ID
- Server IP
- Server name
- Minecraft version
- First/Last seen
- Validation count
- Active status

## Deactivate Server

1. Go to license activations
2. Find the server
3. Click **Deactivate**

This marks the server as inactive and frees up an activation slot.

## Hardware Binding

When a server first validates, it becomes linked to that hardware.

This prevents:

- Copying plugin to another server
- Using same license on multiple machines

### Moving to New Server

To move to a new server:

1. Deactivate old server in panel
2. Start new server - it will activate automatically

### Fixing HARDWARE_LINKED Error

If you see `HARDWARE_LINKED`:

1. Go to panel → Licenses → Your license
2. Find the existing activation
3. Click **Deactivate**
4. Try on new server again

## Activation Limits

| License Type | maxActivations |
|--------------|----------------|
| Single Server | 1 |
| 2 Servers | 2 |
| 5 Servers | 5 |

## API

### Deactivate

```
POST /api/licenses/{id}/deactivate
```

```json
{
  "serverId": "server-identifier"
}
```

### Reactivate

```
POST /api/licenses/{id}/activate
```

```json
{
  "serverId": "server-identifier"
}
```
