# devcontainer(1)


Create `.devcontainer/devcontainer.json`

    {
      "image": "mcr.microsoft.com/devcontainers/base:ubuntu",
      "features": {
        "ghcr.io/devcontainers/features/node:1": {},
        "ghcr.io/devcontainers/features/git:1": {},
        "ghcr.io/devcontainers/features/docker-in-docker:2": {}
      }
    }

Usage

    devcontainer up
    devcontainer exec /bin/bash
