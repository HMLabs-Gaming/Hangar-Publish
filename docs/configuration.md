---
title: Configuration
description: Set the action inputs and read the published version URL.
sidebar:
  order: 3
---

# Configuration

Pass these inputs under `with` in the action step. The three structured inputs take JSON strings. Use a YAML literal block for multiline JSON.

| Input | Required | Value |
| --- | --- | --- |
| `api_token` | Yes | `${{ secrets.HANGAR_TOKEN }}` |
| `slug` | Yes | Existing Hangar project slug |
| `version` | Yes | Plugin version, for example the release tag |
| `channel` | Yes | Project channel such as `Release` or `Beta` |
| `files` | Yes | Nonempty [file array](./files.md) |
| `description` | No | Markdown changelog, empty by default |
| `platform_dependencies` | No | [Platform versions](./dependencies.md), defaults to an empty object |
| `plugin_dependencies` | No | [Plugin requirements](./dependencies.md), defaults to an empty object |

With `id: publish`, a later step can read the Hangar version page at `${{ steps.publish.outputs.upload_url }}`.
