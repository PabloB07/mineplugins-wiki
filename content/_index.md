---
title: "Welcome"
description: "Welcome to the MinePlugins License System Documentation"
---

# Welcome

Welcome to the **MinePlugins License System** documentation.

MinePlugins is a secure licensing solution for Minecraft server plugins with hardware-based license binding.

## Source Code

**[https://github.com/PabloB07/mineplugins-license](https://github.com/PabloB07/mineplugins-license)**

## Features

- **Secure License Validation** - License keys validated against the panel
- **Hardware Binding** - Licenses tied to server hardware to prevent sharing
- **Multi-Server Support** - Activate on multiple servers based on your license
- **Real-time Monitoring** - Track server status and metrics
- **Public Server Status** - Display live server status on your store

## Quick Links

- [Installation](docs/installation/) - Install the plugin on your server
- [Configuration](docs/configuration/) - Configure the plugin
- [Plugin Integration](docs/plugin-integration/) - Integrate into your plugin
- [API Reference](docs/api/) - API endpoints

## Architecture

```
┌─────────────────┐      ┌──────────────────┐
│  Minecraft      │      │   License        │
│  Server         │─────▶│   Panel          │
│  (Plugin)       │◀─────│   (API)          │
└─────────────────┘      └──────────────────┘
```

## Getting Started

1. Install the plugin on your Minecraft server
2. Configure your license key and API token
3. The plugin validates automatically on startup
4. Optionally set up heartbeat for status tracking

For developers, see [Plugin Integration](docs/plugin-integration/) to add license validation to your plugin.
