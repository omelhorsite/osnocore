# osnoCORE

Run a desktop workspace in a single Docker container. Open it in your browser, complete the setup wizard and switch between persistent terminals and web pages in draggable windows.

[Start a workspace](#getting-started)

Under the hood it's a Next.js frontend talking to a WebSocket server that spawns real shells via `node-pty`, with Redis for state and supervisord keeping everything alive.

## Getting started

You need Docker.

For local development (hot reload, source bind-mounted):

```bash
docker compose --profile dev up
```

For production on Linux (requires [Sysbox](https://github.com/nestybox/sysbox) for isolated Docker-in-Docker):

```bash
docker compose -f docker-compose.yml -f docker-compose.sysbox.yml --profile prod up
```

Then open [http://localhost:3000](http://localhost:3000).

On first launch a setup wizard walks you through installing Claude Code and configuring SSH, GitHub CLI, and Git.
