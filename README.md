# InquisitionBot1

A historical Discord bot learning project built with Node.js, Discord.js, Replit Database, and several public APIs.

> **Project status:** Historical / no longer actively maintained. This repository represents an earlier stage of the Discord-bot work that later continued in `Encourage-Bot-JS`.

## What it demonstrates

- Discord message-command handling
- Basic persistence using Replit Database
- API integrations for quotes, jokes and animal content
- Simple randomisation utilities such as dice rolls, coin flips and 8-ball responses
- Early experimentation with bot commands and state

## Local configuration

The bot reads its Discord token from the `TOKEN` environment variable. Optional API credentials should also be provided through environment variables rather than committed to source.

See `.env.example` for the expected variable names. `.env` and `node_modules/` are ignored by Git.

## Security note

This is an older learning repository. Any credential that has previously appeared in Git history should be considered compromised and rotated or revoked at the provider. The current source has been updated to avoid hard-coding the Cat API key.

## Modernization note

The project uses an older Node/Discord.js/Replit-era stack. If revived, it should be upgraded to a current Discord.js version, have deprecated dependencies removed, and receive automated tests and clearer command/module separation.
