---
title: "Configuration"
description: "Configure MinePlugins License Check plugin"
---

# Configuration

Configure the plugin via environment variables or config file.

## Environment Variables

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `MINEPLUGINS_PANEL_BASE_URL` | Yes | Panel URL | `https://yourpanel.com` |
| `MINEPLUGINS_PANEL_API_TOKEN` | Yes | API token | `pk_live_xxxxx` |
| `MINEPLUGINS_PANEL_SERVER_ID` | No | Server ID | `survival-1` |
| `MINEPLUGINS_LICENSE_KEY` | Yes | License key | `MP-XXXX-XXXX` |

## config.yml

`plugins/MinePluginsLicenseCheck/config.yml`:

```yaml
panel:
  enabled: true
  base-url: "https://yourpanel.com"
  api-token: "pk_live_xxxxx"
  server-id: "my-server"
  timeout-connect: 3000
  timeout-request: 5000

license:
  key: "MP-XXXX-XXXX-XXXX-XXXX"
```

## Options

### panel.enabled

Enable/disable validation. Default: `true`

### panel.base-url

Your license panel URL.

### panel.api-token

Get from panel: **Settings** → **API Keys** → **Create New**

### panel.server-id

Unique identifier for each server. Default: `"default"`

### panel.timeout-connect

Connection timeout in ms. Default: `3000`

### panel.timeout-request

Request timeout in ms. Default: `5000`

### license.key

Your license key from the panel.

## Startup Flow

1. Load config file
2. Override with environment variables
3. Validate required settings
4. Create HTTP client
5. Register license service
6. Validate license asynchronously

## Server ID

Use unique server IDs for each server:

```bash
# Server 1
export MINEPLUGINS_PANEL_SERVER_ID="survival-1"

# Server 2
export MINEPLUGINS_PANEL_SERVER_ID="creative-2"
```

This helps identify servers in the panel dashboard.
