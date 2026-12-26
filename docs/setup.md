---
title: Setup
description: Prepare a Hangar project and configure an upload token.
sidebar:
  order: 2
---

# Setup

1. Create your project on Hangar and copy its slug from the project page.
2. In [Hangar API keys](https://hangar.papermc.io/auth/settings/api-keys), create a key with upload permission for that project.
3. In the GitHub repository, open **Settings → Secrets and variables → Actions**. Add the key as the repository secret `HANGAR_TOKEN`.
4. Add the [publish step](./examples.md) after your build in the same job. For local files, check out the project and build the JAR before publishing. For external files, make the download available first.

Use a trusted release trigger. The action runs on Node 24 and uses the Hangar token for publishing.
