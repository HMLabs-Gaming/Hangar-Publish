---
title: Dependencies
description: Declare platform compatibility and required or optional plugins.
sidebar:
  order: 5
---

# Dependencies

## Platform versions

Use a JSON object with a list of version strings per platform. Choose versions your plugin supports from Hangar’s [Paper](https://hangar.papermc.io/api/v1/platforms/paper/versions), [Velocity](https://hangar.papermc.io/api/v1/platforms/velocity/versions) and [Waterfall](https://hangar.papermc.io/api/v1/platforms/waterfall/versions) lists.

| Platform | Supported inputs in action.yml |
| --- | --- |
| `PAPER` | Exact versions such as `1.20.1`, ranges such as `>=1.19.0`, `~1.20.0`, `^1.19.0` or `1.20.x` |
| `VELOCITY` | Exact versions such as `3.2.0` |
| `WATERFALL` | Exact versions such as `1.19` |

```yaml
platform_dependencies: |
  {"PAPER":["1.20.x"],"VELOCITY":["3.2.0"],"WATERFALL":["1.19"]}
```

The resolver fetches versions and subversions from Hangar, filters prereleases and normalizes versions for semver matching on all three platforms. Stick to exact values for the proxies as specified by the action. A two-part value can match multiple patches. Patterns combine as a union. An unmatched pattern logs a warning and contributes no versions.

## Plugin dependencies

Use `name` for the Hangar slug and `required` for a JSON boolean. For a project hosted elsewhere, use its display name and add `externalUrl`.

```yaml
plugin_dependencies: |
  {
    "PAPER": [
      {"name":"Vault","required":true},
      {"name":"PlaceholderAPI","required":false,"externalUrl":"https://www.spigotmc.org/resources/placeholderapi.6245/"}
    ]
  }
```
