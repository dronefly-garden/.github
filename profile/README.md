# Dronefly Project

Dronefly is a bot for naturalists that gives users access to
[iNaturalist](https://www.inaturalist.org) on [Discord](https://discord.com)
chat. It is developed and maintained by the Dronefly Project team.

The Dronefly Discord bot is the first thing we've built — and still our main
application. The framework we're building out of its components is what will let
us build the rest: other chat platforms, chat-style interfaces, and biodiversity
platforms.

The project's code lives in this `dronefly-garden` organization on GitHub: the
`dronefly` organization name was already taken, so the repositories are published
under `dronefly-garden` while the project itself is the Dronefly Project.

Read the documentation at [dronefly.readthedocs.io](https://dronefly.readthedocs.io/).

## Repositories

- [`dronefly`](https://github.com/dronefly-garden/dronefly) — Main repository and Red-DiscordBot cog implementation.
- [`dronefly-core`](https://github.com/dronefly-garden/dronefly-core) — Platform-agnostic domain models, iNaturalist services, and persistence.
- [`dronefly-discord`](https://github.com/dronefly-garden/dronefly-discord) — Shared Discord helpers, formatters, and UI components (Red & `discord.py`).
- [`dronefly-cli`](https://github.com/dronefly-garden/dronefly-cli) — Command-line interface frontend.
- [`dronefly-miner`](https://github.com/dronefly-garden/dronefly-miner) — Fast full-text search of large datasets from iNaturalist and other sources.
- [`dronefly-doc`](https://github.com/dronefly-garden/dronefly-doc) — Project documentation (Read the Docs).
- [`dronefly-bots`](https://github.com/dronefly-garden/dronefly-bots) — Operations: Red configurations, release checklists, backups, and host runbooks.
- [`dronefly-monorepo`](https://github.com/dronefly-garden/dronefly-monorepo) — The workspace root and cross-repo notes.
- [`bombus`](https://github.com/dronefly-garden/bombus) — Standalone `discord.py` bot port.
