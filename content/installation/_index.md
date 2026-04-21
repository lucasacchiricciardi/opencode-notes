---
title: "Installation"
date: 2026-04-21T12:23:56+02:00
draft: false
weight: 10
---

# OpenCode Installation on Debian 13 (Trixie)

This guide provides detailed steps for installing and performing basic operations with OpenCode on Debian 13 (Trixie) Linux distribution.

## Prerequisites and System Requirements

The manual must specify:
- Minimum hardware requirements (modern CPU, 4GB+ RAM recommended)
- Supported Debian 13 versions (testing/unstable branch - Trixie)
- Required dependencies: curl, bash, ca-certificates
- Terminal emulator recommendations (WezTerm, Alacritty, Ghostty, Kitty, or standard GNOME Terminal/Konsole)
- Internet connectivity requirements for installation and model access

## Installation Instructions

The manual must provide detailed steps for:

### Primary installation method using the official install script:
```bash
curl -fsSL https://opencode.ai/install | bash
```

- Verification of installation success by running `opencode --version`
- Alternative installation methods (npm: `npm install -g opencode-ai`)
- Post-installation configuration steps (setting up API keys via `/connect` command)