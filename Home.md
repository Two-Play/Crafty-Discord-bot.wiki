# Crafty Discord Bot

A Discord bot that controls Minecraft servers managed by [Crafty Controller 4](https://craftycontrol.com/). Friends can
list, start, stop and restart servers from Discord without access to the Crafty panel.

> [!WARNING]
> The project is still in development. Use it at your own risk.

## Features

- List servers and show their status: players, version, CPU and RAM
- Start, stop and restart servers. Stop and restart are refused while players are online
- Start Crafty backups (bot owner only)
- Every command works with the `>` prefix and as a slash command with autocomplete
- Auto stop: stop servers that have been empty for a full interval
- Web dashboard with the bot and server status, feature flags and the live log

## Pages

| Page | Content |
|------|---------|
| [[Installation]] | Crafty user, Discord bot, Docker and Python setup |
| [[Configuration]] | All environment variables |
| [[Commands]] | Discord commands and slash command setup |
| [[Web Dashboard]] | Status page, feature flags, logs and security |
| [[Auto Stop]] | How servers without players are stopped |
| [[Troubleshooting]] | Common problems and their fixes |
| [[Development]] | Tests, linters and contributing |

The bot was last checked against Crafty Controller 4.11.
