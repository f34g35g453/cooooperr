# AGENTS.md

Guidance for AI agents working in this repository.

## Repository status

**cooooperr** is currently a stub repository. It contains only `README.md` and has no application source code, dependency manifests, or service definitions yet.

There are no lint, test, build, or run commands until application code is added (for example `package.json`, `pyproject.toml`, `docker-compose.yml`, or similar).

## Cursor Cloud specific instructions

### Services

| Service | Required | Notes |
|---------|----------|-------|
| *(none)* | — | No services are defined in this repository yet. |

When application code is added, update this table with how to start each required service for local development.

### Development tooling (VM)

The Cloud Agent VM includes common tooling that will be available once a stack is chosen:

- **Git** — repository clone/fetch/push works against `origin` on GitHub
- **Node.js** — v22.x via nvm (`node`, `npm`, `pnpm`, `yarn`)
- **Python** — 3.12 (`python3`, `pip`)

Docker is not assumed to be installed unless a future `Dockerfile` or `docker-compose` file is added to the repo.

### Lint / test / run

No commands are defined yet. After manifests or scripts are added, document them here and in the root `README.md`:

- **Lint:** *(TBD)*
- **Test:** *(TBD)*
- **Dev server:** *(TBD)*

### Update script

The VM startup update script is intentionally minimal (`true`) because there are no project dependencies to refresh. When dependency files are introduced, the update script should be updated to match (for example `npm install`, `pnpm install`, or `pip install -r requirements.txt`).
