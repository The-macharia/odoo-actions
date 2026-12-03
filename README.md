# odoo-actions

Composite actions shared by every client repo. Each client keeps only the thin callers in
`templates/`, copied to `.github/workflows/` unchanged; everything client-specific lives in
repo/environment variables.

| Action | Used by |
|---|---|
| `build` | deploy.yml `build` job |
| `deploy` | deploy.yml `deploy` job |
| `backup` | backup.yml |
| `module-upgrade` | deploy.yml `upgrade` job (changed modules), module-upgrade.yml (forced `-u`) |
| `restart-stack` | restart-stack.yml: removes the stack and redeploys it with the image it was running |
| `ssl-renew` | maintenance.yml |
| `observer` | observer.yml: Prometheus, Loki, Grafana and exporters next to the stack (see [Observer](#observer)) |
| `inject-passwords` | deploy.yml: fills `db_password` and `admin_passwd` into the config before it reaches the server |
| `rotate-passwords` | rotate-passwords.yml: sets a new Odoo database password with the rest of the stack stopped, and renders it and the master password into the live config |

`bin/odoo-run` clones image, network and mounts from the live `<stack>_odoo` service, so no
workflow names a network or volume.

Both password actions, and `deploy` when given `db-password`, take the secret `ODOO_DB_PASSWORD` and the variable
`ODOO_ADMIN_PASSWD`; the repo keeps the two keys blank in its config, and `bin/inject-passwords` is the one place that
fills them in. rotate-passwords.yml writes both to the environment it runs for. To take a client's passwords out of its
repo: add rotate-passwords.yml and the deploy.yml inputs, run Rotate Passwords, then blank both keys in the config.

## Where the image is built

| | Client with Docker Hub | Client without a registry |
|---|---|---|
| `IMAGE_REPO` | `acme/odoo` | unset |
| Build runs on | GitHub-hosted runner | the client's server (`RUNNER`) |
| Image | deployed as `acme/odoo:<branch>`, also pushed as `:<sha>` | kept locally as `localhost/<repo>:<sha>` |
| `DOCKER_USER` / `DOCKER_PAT` | client's account (push + pull) | only if the base image is private on Docker Hub |
| Rollback | re-run all jobs of an old deploy (rebuilds the old sha as `:<branch>`) | re-run an old deploy (rebuilds the old sha) |

The `localhost/` prefix keeps swarm from ever pulling a same-named public image from Docker Hub.
Server builds use the production host's CPU and memory while they run.

## Per-client setup

Repo variables:

| Variable | Meaning | Default |
|---|---|---|
| `RUNNER` | self-hosted runner label | — |
| `IMAGE_REPO` | registry repo to push to; unset builds on the server | unset |
| `BASE_IMAGE` | image passed as `BASE_IMAGE` | `muritechnologies/odoo-enterprise:18.0` |
| `BUILDER` | Docker Build Cloud endpoint; unset uses buildx with the GitHub Actions cache | unset |
| `SUBMODULES` | `true` builds with submodules (shared modules such as `oo_fleet_management`) at the tip of their tracked branch | unset |

Environments `production` (branch `main` only) and `stage`, each with:

| Variable | Example | Default |
|---|---|---|
| `STACK` | `acme` | — |
| `MAIN_DB` | `acme_prod` | — |
| `UPGRADE_DB` | `acme_prod,acme_test` | every database on the image's Odoo series |
| `NETWORK` | `odoo_swarm` / `stage_swarm` | `odoo_swarm` |
| `COMPOSE_FILE` | `stage-compose.yml` | `docker-compose.yml` |
| `PROJECT_DIR` | `/home/odoo/stage` | `/home/odoo/odoo` |
| `BACKUP_DIR` | | `/home/odoo/backups` |
| `DB_STACK` | `odoo` | the stack itself; set when this stack uses another stack's Postgres |
| `TELEGRAM_CHAT_ID` | `-1001234567890` | unset: backups post no notices |

Do not add required reviewers to `production`: scheduled backups and maintenance run in it and
would wait for approval.

Secrets: `DOCKER_USER`, `DOCKER_PAT` (see the table above for when they are needed), and
`PRIVATE_TOKEN_PAT` with read access to private submodules when `SUBMODULES` is set. `TELEGRAM_BOT_TOKEN`
(a @BotFather bot in that chat) makes every backup post its result:
- **done:** posted silently, with file, size and duration;
- **failed**, or **stopped** (cancelled or timed out): posted with sound.

An organization-level secret and variable cover every repo at once.

The compose file joins the external network the deploy action creates:

```yaml
networks:
  odoo_swarm:
    external: true
```

Stacks sharing a host (prod + stage, or two clients on one server) need distinct networks, otherwise the
`db` service name resolves across stacks.

## Releasing

Tag `v1` and move it on each compatible release; callers pin `@v1`.

## Other workflows in this repo

`.github/workflows/image_builder.yml` builds the root `Dockerfile` to GHCR; `module_migrator.yml`
is a stub for migrating module repos between Odoo versions.

## Observer

`observer/` is a thin wrapper. It fetches
[The-macharia/odoo-observer](https://github.com/The-macharia/odoo-observer) and runs its `deploy.sh`.
That repo holds the stack, dashboards, alert rules, setup steps and runbooks.

Which repo and version it fetches comes from one input:

```
observer: The-macharia/odoo-observer@v1
```

That's `<owner/repo or git URL>@<tag, branch or commit>`, written into each client's
`.github/workflows/observer.yml`. Edit that line to switch repo or pin a version (`@v1.0.1`).
