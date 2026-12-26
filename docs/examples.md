---
title: Examples
description: Publish a built Paper plugin from a GitHub release.
sidebar:
  order: 6
---

# Examples

## Published release

Add this step to a job triggered by `release` with `types: [published]` after building the plugin. Set the repository variable `HANGAR_SLUG` to your project slug and adjust the path and compatibility list.

```yaml
- name: Publish to Hangar
  id: publish
  uses: HMLabs-Gaming/Hangar-Publish@v2.3.1
  with:
    api_token: ${{ secrets.HANGAR_TOKEN }}
    slug: ${{ vars.HANGAR_SLUG }}
    version: ${{ github.event.release.tag_name }}
    channel: ${{ github.event.release.prerelease && 'Beta' || 'Release' }}
    description: ${{ github.event.release.body }}
    files: |
      [{"path":"build/libs/!(*-sources|*-javadoc).jar","platforms":["PAPER"]}]
    platform_dependencies: |
      {"PAPER":["1.20.x"]}
```

## Shared build

For a JAR supporting Paper and Velocity, replace both JSON inputs with the following values. Check the [version lists](./dependencies.md) for your build.

```yaml
files: |
  [{"path":"build/libs/!(*-sources|*-javadoc).jar","platforms":["PAPER","VELOCITY"]}]
platform_dependencies: |
  {"PAPER":["1.20.x"],"VELOCITY":["3.2.0"]}
```
