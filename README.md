# Neovim configuration (yixianlye)

## Overview

This repository contains a personal, opinionated Neovim configuration written in Lua. It uses Lazy.nvim to manage plugins and organizes configuration under `lua/yixianlye/*`. The setup focuses on: fast startup, a robust LSP experience, modern completion, and convenient fuzzy finding.

Key features

- Plugin-managed with Lazy.nvim (see `lua/yixianlye/lazy.lua`)
- Language Server Protocol (LSP) integrations and sensible keymaps (`lua/yixianlye/plugins/lsp/lspconfig.lua`)
- Treesitter-powered syntax and highlighting
- Telescope for fuzzy-finding
- Preconfigured completion (nvim-cmp) and common developer tooling
- Plugins pinned in `lazy-lock.json` for reproducibility

## Requirements

- Neovim 0.9+ (recommended) or the latest stable release supporting Lua configs
- Git
- Optional but recommended: ripgrep, fd, and a system package for building native modules

## Installation

Clone this repository into your Neovim config directory (replace `<repo>` with the repository URL):

```bash
# Clone into your nvim config dir
git clone <repo> ~/.config/nvim

# Open Neovim and allow the plugin manager to bootstrap and install plugins
nvim
```

On first run Lazy.nvim will download and install plugins. For LSP servers, use the included Mason configuration (if present) or install servers manually per language.

## Layout

- `init.lua` — entrypoint that bootstraps the config
- `lua/yixianlye/lazy.lua` — Lazy.nvim plugin list
- `lua/yixianlye/core/` — core settings, keymaps, options
- `lua/yixianlye/plugins/` — per-plugin configuration (LSP, Telescope, Treesitter, etc.)
- `lazy-lock.json` — plugin lockfile for reproducible installs

Notable file: `lua/yixianlye/plugins/lsp/lspconfig.lua` configures `nvim-lspconfig` including per-server settings and keymaps.

## Customization

- Edit `lua/yixianlye/core/options.lua` and `lua/yixianlye/core/keymaps.lua` to change core behaviour.
- Add or remove plugins in `lua/yixianlye/lazy.lua` and run Neovim to allow Lazy.nvim to update.
