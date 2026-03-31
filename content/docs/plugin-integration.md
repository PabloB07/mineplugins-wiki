---
title: "Plugin Integration"
description: "Integrate MinePlugins License Check into your plugin"
---

# Plugin Integration

Integrate MinePlugins License Check into your plugin for automatic license validation.

## Source Code

**[https://github.com/PabloB07/mineplugins-license](https://github.com/PabloB07/mineplugins-license)**

## Overview

MinePluginsLicenseCheck is a standalone plugin that:
- Validates license on server startup
- Registers a LicenseService for other plugins to use

## Using with MinePluginsLicenseCheck

If you're using a plugin that requires MinePluginsLicenseCheck:

1. Install MinePluginsLicenseCheck in your plugins folder
2. Configure the license key and API token
3. Your plugin will be validated automatically

## For Plugin Developers

If you're creating a plugin and want to use MinePlugins:

### Option 1: Use Existing Service (No Duplicate Validation)

Use this ONLY if you need to validate a **different license** than the one configured in MinePluginsLicenseCheck, or to get license info.

> ⚠️ **Don't validate again** if MinePluginsLicenseCheck already validates your license. Your plugin will work automatically!

```java
import com.mineplugins.license.api.LicenseService;
import com.mineplugins.license.model.LicenseValidationResult;
import java.util.Map;

public class MyPlugin extends JavaPlugin {
    
    @Override
    public void onEnable() {
        // MinePluginsLicenseCheck already validates on startup!
        // Your plugin will be disabled if invalid.
        // Just check if validation succeeded:
        
        LicenseService licenseService = getServer()
            .getServicesManager()
            .load(LicenseService.class);
        
        if (licenseService != null) {
            // Optional: Get license info if needed
            // This won't trigger a new validation
            getLogger().info("License system available");
        }
        
        getLogger().info("MyPlugin enabled - license validated by MinePluginsLicenseCheck");
    }
}
```

### Option 2: Create Your Own Client (For Library Users)

Create your own PanelLicenseClient when using the license-client library:

```java
import com.mineplugins.license.remote.PanelLicenseClient;
import com.mineplugins.license.api.LicenseService;
import com.google.gson.Gson;

public class MyPlugin extends JavaPlugin {
    
    private LicenseService licenseService;
    
    @Override
    public void onEnable() {
        String baseUrl = getEnvOrConfig("PAPER_LIC_PANEL_URL", "panel-url", "");
        String apiToken = getEnvOrConfig("PAPER_LIC_API_TOKEN", "api-token", "");
        String serverId = getConfig().getString("server-id", "default");
        
        PanelLicenseClient client = new PanelLicenseClient(
            getLogger()::warning,
            baseUrl,
            "Authorization",
            "Bearer " + apiToken,
            serverId,
            3000,
            5000,
            "/api/validate"
        );
        
        licenseService = new LicenseService("default", client);
        
        // Only validate here if you're using the library directly!
        // Don't use this if MinePluginsLicenseCheck is installed
        validateLicense();
    }
    
    private void validateLicense() {
        String licenseKey = getConfig().getString("license-key");
        
        Map<String, Object> serverData = Map.of(
            "version", getServer().getVersion(),
            "serverName", getServer().getMotd(),
            "minecraftVersion", getServer().getMinecraftVersion(),
            "onlineMode", getServer().getOnlineMode(),
            "maxPlayers", getServer().getMaxPlayers(),
            "onlinePlayers", getServer().getOnlinePlayers().size()
        );
        
        licenseService.validateLicense(licenseKey, serverData).thenAccept(result -> {
            if (result.isValid()) {
                getLogger().info("License valid!");
            } else {
                getLogger().severe("License invalid!");
                getServer().getPluginManager().disablePlugin(this);
            }
        });
    }
    
    private String getEnvOrConfig(String env, String config, String def) {
        String val = System.getenv(env);
        return val != null ? val.trim() : getConfig().getString(config, def).trim();
    }
}
```

## When to Use Which?

| Scenario | Use |
|----------|-----|
| Your plugin requires MinePluginsLicenseCheck | **Nothing!** It's already validated |
| You want to validate a different license | Option 1 (use existing service) |
| You embed the license-client library | Option 2 (create your own client) |

## PanelLicenseClient

### Constructor

```java
PanelLicenseClient(
    Consumer<String> logger,        // Logger consumer
    String baseUrl,                  // Panel URL
    String authHeaderName,           // Header name (e.g., "Authorization")
    String authHeaderValue,          // Header value (e.g., "Bearer token")
    String serverId,                 // Server ID
    int connectTimeout,              // Connection timeout ms
    int readTimeout,                // Read timeout ms
    String validateEndpoint          // Validation endpoint
)
```

### Methods

```java
CompletableFuture<PanelValidationResponse> validateLicense(
    String licenseKey, 
    Map<String, Object> serverData
)
```

## LicenseValidationResult

```java
// Check if valid
result.isValid();

// Get error code
result.getError();

// Get message
result.getMessage();

// Get hint
result.getHint();

// Get license info
result.getLicenseInfo().ifPresent(info -> {
    info.getProductName();
    info.getStatus();
    info.getExpiresAt();
});
```

## pom.xml Dependency

Add to your pom.xml:

```xml
<dependency>
    <groupId>com.mineplugins</groupId>
    <artifactId>license-lib</artifactId>
    <version>1.0.0</version>
</dependency>
```

Or use the check plugin directly as a dependency.
