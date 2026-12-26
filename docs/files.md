---
title: Files
description: Choose local JARs, glob patterns or external downloads.
sidebar:
  order: 4
---

# Files

Each item in `files` needs a nonempty `platforms` array with uppercase names. A shared JAR can list several platforms. Use separate entries for different builds.

## Upload from the runner

```yaml
files: |
  [
    {"path":"build/libs/!(*-sources|*-javadoc).jar","platforms":["PAPER"]},
    {"path":"proxy/build/libs/*.jar","platforms":["VELOCITY"]}
  ]
```

The action resolves each path with fast-glob from the working directory. Every match is uploaded with the listed platforms. A pattern with zero matches fails the step. Use a specific filename when the directory also contains development builds.

## Link an existing download

```yaml
files: |
  [{"url":true,"externalUrl":"${{ github.event.release.assets[0].browser_download_url }}","platforms":["PAPER"]}]
```

Use this expression only when the first release asset is the intended JAR. Set `url` to the JSON boolean `true` and supply the direct download URL in `externalUrl`. Omit `path` because it takes precedence. The action sends the link to Hangar without uploading the file.
