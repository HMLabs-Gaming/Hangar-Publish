---
title: Troubleshooting
description: Diagnose input, file resolution and Hangar upload errors.
sidebar:
  order: 7
---

# Troubleshooting

- **Missing input or invalid JSON** — Check the [input names](./configuration.md), double quotes, commas and boolean values. Each file needs at least one platform.
- **No files found** — List the build directory in the same job. Match the exact case and check the [glob](./files.md) against the generated filenames.
- **Authentication or project error** — Check the secret name, project slug and upload permission. Refresh an expired key in Hangar and replace the GitHub secret.
- **No matching versions** — Compare the pattern with Hangar’s [platform lists](./dependencies.md). Use exact proxy versions and check for prerelease filters.
- **Upload rejected** — Check the response for an existing version, unavailable channel or invalid dependency. Confirm the download is public when using an external URL.

For reproducible failures, open an [issue](https://github.com/HMLabs-Gaming/Hangar-Publish/issues) with the action tag, sanitized inputs and error message. Remove tokens and private URLs.
