---
title: "Installation"
description: "Install MinePlugins License Check plugin on your Minecraft server"
---

# Installation

Install the MinePlugins License Check plugin to validate plugin licenses on your Minecraft server.

## Source Code

The source code is available on GitHub:

**[https://github.com/PabloB07/mineplugins-license](https://github.com/PabloB07/mineplugins-license)**

## Choose ONE Option

> ⚠️ **Important:** Don't use both options! Choose the one that fits your needs.

| Option | Use Case |
|--------|----------|
| **MinePluginsLicenseCheck** | You just need license validation, no coding |
| **MinePluginsLicenseClient** | You're building a plugin and want to embed the client |

## Option 1: MinePluginsLicenseCheck (Standalone)

Use this if you just want to validate licenses without building your own client. Other plugins can use the service via Bukkit Services Manager.

### Installation

1. Download `MinePluginsLicenseCheck-x.x.x.jar` from the panel, **OR** build from source:
   ```bash
   git clone https://github.com/PabloB07/mineplugins-license.git
   cd mineplugins-license
   mvn package -DskipTests
   # Output: license-check/target/mineplugins-license-check-1.0.0.jar
   ```
2. Place in `plugins/` folder
3. Restart server
4. Configure license key and API token

### Configuration

Primary configuration via **environment variables**:

| Variable | Required | Description |
|----------|----------|-------------|
| `MINEPLUGINS_PANEL_BASE_URL` | Yes | Panel URL |
| `MINEPLUGINS_PANEL_API_TOKEN` | Yes | API token |
| `MINEPLUGINS_PANEL_SERVER_ID` | No | Server ID (default: "default") |
| `MINEPLUGINS_LICENSE_KEY` | Yes | License key |

Or via config.yml:

```yaml
panel:
  enabled: true
  base-url: "https://yourpanel.com"
  api-token: "pk_live_xxxxx"
  server-id: "survival-1"
  timeout-connect: 3000
  timeout-request: 5000

license:
  key: "MP-XXXX-XXXX-XXXX-XXXX"
```

Environment variables take precedence over config.yml.

### Starting the Server

```bash
export MINEPLUGINS_PANEL_BASE_URL="https://yourpanel.com"
export MINEPLUGINS_PANEL_API_TOKEN="your-token"
export MINEPLUGINS_LICENSE_KEY="MP-XXXX-XXXX-XXXX-XXXX"
export MINEPLUGINS_PANEL_SERVER_ID="server-1"

java -jar paper.jar
```

### Console Output

Success:
```
[MinePluginsLicenseCheck] Validating license...
[MinePluginsLicenseCheck] ✓ License is valid!
[MinePluginsLicenseCheck]   Product: My Plugin
[MinePluginsLicenseCheck]   Status: ACTIVE
[MinePluginsLicenseCheck]   Expires: 2026-12-31
```

Failed:
```
[MinePluginsLicenseCheck] Validating license...
[MinePluginsLicenseCheck] ✗ License validation failed!
[MinePluginsLicenseCheck]   Error: NOT_FOUND
[MinePluginsLicenseCheck]   Hint: Please check your license key and try again.
```

## Installation (Option 2: License Client Library)

Add as dependency in your `pom.xml`, or build from source:

```bash
git clone https://github.com/PabloB07/mineplugins-license.git
cd mineplugins-license
mvn install -DskipTests
```

Then add dependency:

```xml
<dependency>
    <groupId>com.mineplugins</groupId>
    <artifactId>mineplugins-license-client</artifactId>
    <version>1.0.0</version>
</dependency>
```

### Configuration

Uses `PAPER_LIC_*` environment variables:

| Variable | Config Option | Required |
|----------|---------------|----------|
| `PAPER_LIC_PANEL_URL` | panel-url | Yes |
| `PAPER_LIC_API_TOKEN` | api-token | Yes |
| `PAPER_LIC_SERVER_ID` | server-id | No |

Or via config.yml:

```yaml
panel-url: "https://yourpanel.com"
api-token: "pk_live_xxxxx"
server-id: "my-server"
license-key: "MP-XXXX-XXXX-XXXX-XXXX"
```

### Code Example

```java
import com.mineplugins.license.LicenseClientService;
import com.google.gson.Gson;

public class MyPlugin extends JavaPlugin {
    
    private LicenseClientService licenseService;
    
    @Override
    public void onEnable() {
        String panelUrl = getEnvOrConfig("PAPER_LIC_PANEL_URL", "panel-url", "");
        String apiToken = getEnvOrConfig("PAPER_LIC_API_TOKEN", "api-token", "");
        String serverId = getConfig().getString("server-id", "default");
        String licenseKey = getConfig().getString("license-key", "").trim();
        
        licenseService = new LicenseClientService(
            this, new Gson(), panelUrl, apiToken, serverId, licenseKey
        );
        
        // Validate
        ValidationResult result = licenseService.validate("my-plugin");
        if (result.isValid()) {
            getLogger().info("License valid!");
        } else {
            getLogger().severe("License invalid: " + result.getError());
            getServer().getPluginManager().disablePlugin(this);
        }
    }
    
    private String getEnvOrConfig(String env, String config, String def) {
        String val = System.getenv(env);
        return val != null ? val.trim() : getConfig().getString(config, def).trim();
    }
}
```

## Disable Validation (Development)

```yaml
panel:
  enabled: false
```

## Troubleshooting

### Missing Configuration

```text
License key not configured! Set license.key in config or MINEPLUGINS_LICENSE_KEY env.
API token not configured. Set panel.api-token in config or MINEPLUGINS_PANEL_API_TOKEN env.
Base URL not configured. Set panel.base-url in config or MINEPLUGINS_PANEL_BASE_URL env.
```

### Connection Failed

Check:

- Panel URL is correct
- Internet access
- Firewall rules
