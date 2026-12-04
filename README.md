<div align="center">

# Lab-in-a-Box

**A self-hosted infrastructure and identity governance lab.**

Thirty containers by default: identity, secrets, observability, object storage, Git hosting and a
local LLM. All provisioned and wired together automatically. Two more services, Qdrant and Watchtower,
are available through optional Compose profiles (thirty-two in the full catalogue).

**Release version:** v2.0.2 ([release history](https://github.com/chriswayneh/lab-in-a-box/releases)), with identity lifecycle automation, access reviews, and role-based access to monitoring interfaces.

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Docker Compose](https://img.shields.io/badge/Docker%20Compose-v2.20%2B-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Services](https://img.shields.io/badge/services-32-38bdf8)](docs/SERVICES.md)
[![Setup](https://img.shields.io/badge/setup-1%20command-34d399)](#quick-start)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-blueviolet.svg)](CONTRIBUTING.md)
[![CI](https://github.com/chriswayneh/lab-in-a-box/actions/workflows/ci.yml/badge.svg)](https://github.com/chriswayneh/lab-in-a-box/actions/workflows/ci.yml)
[![Security](https://github.com/chriswayneh/lab-in-a-box/actions/workflows/security.yml/badge.svg)](https://github.com/chriswayneh/lab-in-a-box/actions/workflows/security.yml)

[Quick start](#quick-start) ·
[Architecture](#architecture) ·
[Services](#services) ·
[Security](#security) ·
[AI](#ai) ·
[Demo](docs/demo.md) ·
[Roadmap](#roadmap) ·
[Contributing](CONTRIBUTING.md)

</div>

---

## What this is

**In plain words:** Lab-in-a-Box runs a small pretend company on one computer. It has a sign-in server (Keycloak) with seeded users and groups, a password vault (Vault), a Git server (Gitea), and dashboards (Grafana). Its lifecycle automation then adds, moves, and removes those users across all three systems. Other tools show what each person can reach and why, and run access reviews that keep evidence. It is for learning and demonstrating identity and access management (IAM), not for running real accounts.

**What it shows:** joiner, mover, and leaver automation; group-based access control; access reviews; secrets management; and monitoring, all wired together with Docker Compose.

This is a local lab, not a production system. Passwords published for this lab are dev-only credentials. Published ports 80, 443, and 2222 bind to all interfaces by default and may be reachable from other machines, depending on host firewall and network settings. PostgreSQL and Redis stay on `127.0.0.1` only. Read the [security model](docs/security.md) before the service list.

Docker Compose builds MinIO from pinned official source, then starts the services and their initialization jobs: database setup, realm imports,
dashboard provisioning, secrets policies, and service integrations.

```bash
git clone https://github.com/chriswayneh/lab-in-a-box.git
cd lab-in-a-box
make up        # or: bash scripts/generate-secrets.sh && docker compose up -d
```

The first step creates your own `.env` with fresh random passwords. Without it the lab refuses to start
and tells you to run `make secrets`.

<https://lab.localhost> is the front door and links to everything else.

After the first build and service startup, you have a running identity provider with a populated realm, a secrets manager with
policies and roles, dashboards already showing live container metrics, an object store with buckets,
a Git server with an administrator, and a local language model you can chat with. All of it sits behind
a single reverse proxy on friendly hostnames, with no entry added to your `hosts` file.

The documentation covers the provisioning flow, identity workflows, and differences between this
local lab and a production deployment.

### What you get

| | |
| --- | --- |
| **Identity** | Keycloak with a seeded realm: 4 users, 5 groups, 6 roles, 6 OIDC clients, brute-force protection and a password policy |
| **Identity lifecycle** | Joiner/Mover/Leaver automation across Keycloak, Vault and Gitea. Group-based RBAC, access diffing, session and refresh-token revocation, repository custody transfer, redacted audit records |
| **RBAC simulator** | Read-only: answers "what can this person reach, and why?" Resolves live Keycloak, Vault and Gitea state, explains every grant's source, surfaces entitlement drift |
| **Access review** | Campaign-based recertification built on the simulator above: snapshot, approve/revoke per entitlement, remediate through the same JML adapters, retained evidence |
| **Secrets** | Vault with KV v2, transit encryption, AppRole for machines, userpass for humans, and least-privilege ACL policies |
| **Observability** | Prometheus, Alertmanager, Grafana, Loki and Promtail: 4 provisioned dashboards, 11 evaluating rules routed with grouping and inhibition, and parsed Keycloak/Vault audit evidence |
| **AI** | Ollama with a model pulled automatically, Open WebUI wired to it, optional Qdrant for retrieval |
| **Platform** | Gitea with Actions enabled, MinIO with buckets, policies, versioning and lifecycle rules |
| **Edge** | Traefik with automatic service discovery, TLS, rate limiting, security headers, and Keycloak forward-auth (oauth2-proxy) for Prometheus, Alertmanager and the Traefik dashboard |
| **Operations** | Portainer, pgAdmin, Adminer, backups, health checks and a Makefile that explains itself |

---

## Zero-trust principles and trust boundaries

The lab demonstrates zero-trust principles through explicit identity, least privilege, and reviewable access decisions. A running service or an existing account is not evidence that every entitlement remains appropriate.

- **Identity lifecycle:** group-based access and joiner, mover, and leaver workflows make grants and revocation explicit, including session and refresh-token revocation.
- **Effective-access review:** the read-only RBAC simulator explains grants from live service state. Access-review campaigns retain decisions and remediation evidence.
- **Scoped secrets access:** Vault ACL policies separate permissions by role rather than giving every identity administrative access.
- **Separated service networks:** services join selected Compose networks; network placement and credential handling are documented alongside their limitations.
- **Forward-auth at the edge:** Prometheus, Alertmanager and the Traefik dashboard require a Keycloak login via oauth2-proxy (`oauth.${LAB_DOMAIN}`); Grafana continues to scrape Prometheus on the internal network.

This remains a local lab, not a complete enterprise zero-trust architecture. Shipped development credentials must be replaced before handling sensitive data. The host, service administrators, privileged monitoring, and components with direct Docker socket access remain trusted. Network separation alone does not authenticate a caller. See the [security model](docs/security.md) for the exact boundaries and deliberate development exceptions.

## Demo

<p align="center"><img src="docs/assets/demo.gif" alt="Lab-in-a-Box demo recorded on main after v2.0.2: make help, compose config, and identity unit tests offline" width="100%"></p>

The GIF was recorded on main after v2.0.2 (offline checks: `make help`, Compose config, identity unit tests; 139 passed). No full lab stack. [Run the demo](docs/demo.md).

## Screenshots

> Screenshots below were captured from the local development lab. They use only the project's
> local service names and demo interfaces.

<div align="center">

| Landing page | Grafana overview |
| :---: | :---: |
| ![Landing page](screenshots/landing-page-live.png) | ![Grafana](screenshots/grafana-overview-live.png) |
| Every active service, with live reachability | The provisioned Lab Overview dashboard |

| Keycloak after sign-in | Traefik routers |
| :---: | :---: |
| ![Keycloak admin console, Users list in the Lab-in-a-Box realm (alice, bob, carol, dave)](screenshots/keycloak-admin-desktop.png) | ![Traefik HTTP routers for the lab services, each with a green status](screenshots/traefik-dashboard.png) |
| Keycloak Users list in the Lab-in-a-Box realm, after sign-in | Signed-in Traefik HTTP routers page, each lab service green (captured Oct 12, 2026) |

</div>

---

## Quick start

### Requirements

| | Minimum | Comfortable |
| --- | --- | --- |
| Docker Engine | 24.0 | latest |
| Docker Compose | v2.20 (for `include:`) | latest |
| RAM | 8 GB | 16 GB |
| Disk | 20 GB free | 40 GB free |
| CPU | 4 cores | 8 cores |

Optional: GNU `make` and `bash` for the convenience targets. Everything works without them, and
the equivalent `docker compose` command is shown alongside each target below.

<details>
<summary><strong>Windows, macOS and Linux notes</strong></summary>

**Windows.** Install [Docker Desktop](https://docs.docker.com/desktop/install/windows-install/) with the
WSL 2 backend. Use Git Bash (ships with [Git for Windows](https://git-scm.com/download/win)) or a WSL
shell to run `make`. In plain PowerShell, use the `docker compose` commands directly.

**macOS.** Docker Desktop or [OrbStack](https://orbstack.dev/). Give Docker at least 8 GB of RAM in
Settings → Resources, or Keycloak and Ollama will fight over memory.

**Linux.** Docker Engine plus the Compose plugin. If your user is not in the `docker` group you will
need `sudo` for every command.

</details>

### Run it

**Windows / easiest path.** Open PowerShell and paste these four lines. Docker Desktop must be
running first, and Git for Windows provides the `bash` command used in step three.

```powershell
git clone https://github.com/chriswayneh/lab-in-a-box.git
cd lab-in-a-box
bash scripts/generate-secrets.sh
docker compose up -d
```

Step three creates your own `.env` file with fresh random passwords. You only run it once; running it
again keeps your existing passwords. Skip it and the lab stops right away with a message naming the
missing passwords: none of the service passwords, tokens or client secrets has a built-in default any
more.

The first run builds MinIO from checksum-verified official source because upstream community images are unavailable. Build dependencies are pinned; no host Go installation or registry login is needed. Allow extra build time and internet access on first run. Later runs reuse build layers. See [MinIO builds](docs/minio-builds.md).

Every password, token and client secret must be generated for your machine before the lab
starts, including the demo users' password and the four file-based secrets (PostgreSQL, MinIO,
Grafana, Portainer). The `secrets/*.txt` files in the repo are only placeholders so Compose can read
its files; a startup job refuses them. The simplest path is `make up` below, which runs `make secrets`
for you. The lab is intended only for a trusted local network. HTTP, HTTPS, and Gitea SSH bind to all interfaces
by default; `*.lab.localhost` names do not restrict network access. Keep the lab off untrusted
networks and read the [security model](docs/security.md) before exposing it beyond this computer.

**Use unique passwords (recommended).** On macOS/Linux, or in Git Bash/WSL on Windows, run:

```bash
make up
```

`make up` generates unique credentials on the first run, checks that every required credential is set,
then starts the lab. `make update` and `make restore` run the same check before they change anything. File-backed credentials live in the git-ignored
`secrets/local/` directory. See them any time with `make creds`.

> **Got "REDIS_PASSWORD is missing or empty" (or another name), or "Missing, empty or placeholder
> credentials" from `secrets-init`?** Your `.env` predates this check or was copied by hand.
> The message names what is wrong (never the value). `name(file)` means a file in `secrets/local/`.
> On a fresh lab, run `make secrets`. On a lab you already use, add the missing names to `.env` with the
> values the lab is actually running with. Changing a password in `.env` alone does not change it inside
> a service that already stored it, such as Keycloak, PostgreSQL or Gitea.

If you already started with the shipped defaults, use the following only to reinitialize a disposable lab with generated credentials:

> **Data loss:** `make clean` deletes all lab volumes, including databases, Git repositories,
> object storage, dashboards, chat history, and downloaded models. Back up anything you need
> before proceeding. This is a reset, not an in-place password rotation procedure.

```bash
make secrets && make clean && make up
```

<details>
<summary><strong>Why <code>clean</code> is needed after rotating credentials</strong></summary>

Keycloak, Gitea, Grafana and MinIO each store a hash of their administrator password inside their own
volume on first boot. Changing the value in `.env` afterwards changes what the lab *offers*, not what
those services *expect*, so the login silently keeps failing with the old password. Recreating the
volumes is what makes the new credential take effect.

</details>

### Watch it come up

```bash
make logs      # follow everything      →  docker compose logs -f
make health    # container, job and route status
make creds     # every URL and password
```

First boot takes a few minutes: it pulls around 6 GB of images and downloads a language model.
Later starts take seconds.

### Open it

Everything lives on `*.lab.localhost`, which resolves to `127.0.0.1` on every modern operating system
under [RFC 6761](https://www.rfc-editor.org/rfc/rfc6761#section-6.3). No `hosts` file editing, no DNS setup.

**<https://lab.localhost>** is the front door and links to everything else.

> **Note**
> Your browser will warn about the certificate. That is expected: the lab generates a self-signed one so
> that HTTPS works with zero setup. For Windows, the two-copy-and-paste-step fix is in
> [Trusted local HTTPS](#trusted-local-https-windows) below.

---

## Architecture

```mermaid
graph TB
    User(["Browser"])

    subgraph edge["lab_edge (public)"]
        Traefik["<b>Traefik</b><br/>routing · TLS · rate limits"]
        Landing["Landing page"]
    end

    subgraph iam["Identity & Secrets"]
        Keycloak["<b>Keycloak</b><br/>OIDC · SAML"]
        OAuth2Proxy["oauth2-proxy<br/>forward-auth"]
        Vault["<b>Vault</b><br/>KV · transit · AppRole"]
    end

    subgraph ai["lab_ai"]
        OpenWebUI["Open WebUI"]
        Ollama["<b>Ollama</b><br/>local LLM"]
        Qdrant["Qdrant<br/><i>optional</i>"]
    end

    subgraph obs["lab_observability"]
        Prometheus["Prometheus"]
        Alertmanager["Alertmanager"]
        Grafana["<b>Grafana</b>"]
        Loki["Loki"]
        Promtail["Promtail"]
        cAdvisor["cAdvisor"]
    end

    subgraph platform["Platform"]
        Gitea["Gitea"]
        MinIO["MinIO"]
    end

    subgraph data["lab_data (isolated, no internet)"]
        Postgres[("PostgreSQL")]
        Redis[("Redis")]
    end

    subgraph socket["lab_socket (isolated)"]
        SocketProxy["Socket proxy<br/><i>read-only Docker API</i>"]
    end

    User -->|"443"| Traefik
    Traefik --> Landing & Keycloak & OAuth2Proxy & Vault & Grafana & OpenWebUI & Gitea & MinIO & Prometheus & Alertmanager

    Keycloak --> Postgres
    Gitea --> Postgres & Redis

    OpenWebUI --> Ollama
    OpenWebUI -.-> Qdrant

    cAdvisor --> Prometheus
    Promtail --> Loki
    Prometheus --> Alertmanager
    Prometheus --> Grafana
    Loki --> Grafana

    SocketProxy -.->|discovery| Traefik
    SocketProxy -.->|log collection| Promtail

    Keycloak -.->|"SSO (optional)"| Grafana

    classDef store fill:#1e293b,stroke:#475569,color:#e2e8f0
    class Postgres,Redis store
```

### Five networks

The stack uses five Docker networks to limit service-to-service connectivity. A service can only reach
what it shares a network with.

| Network | Isolated | What lives there |
| --- | :---: | --- |
| `lab_edge` | | Traefik and everything with an HTTP route |
| `lab_data` | 🔒 | PostgreSQL, Redis and their clients. No internet access, in or out |
| `lab_observability` | | Scrape targets, log shippers and their backends |
| `lab_ai` | | Model serving (needs egress to download model weights) |
| `lab_socket` | 🔒 | The read-only Docker API proxy |

The AI network has no route to the identity database. Docker network segmentation enforces that
boundary.

### Startup order

Services declare what they need, and Compose starts them in dependency order, waiting on
*healthchecks* rather than guessing with `sleep`.

```text
socket-proxy ──▶ traefik
postgres ────┬─▶ keycloak ──▶ keycloak-init
             └─▶ gitea ─────▶ gitea-init
redis ───────┘
cadvisor ────▶ prometheus ─┬─▶ grafana
loki ────────▶ promtail    │
             loki ─────────┘
ollama ──────┬─▶ ollama-init
             └─▶ open-webui
minio ───────▶ minio-init
vault ───────▶ vault-init
```

A full generated graph lives in [`architecture/dependency-graph.mmd`](architecture/dependency-graph.mmd),
and a deeper walkthrough, covering the ASCII diagram, the request path and the provisioning model, is in
[`docs/architecture.md`](docs/architecture.md).

### One project, six files

A single 1,500-line compose file is unreviewable. This one uses the Compose Spec `include:` directive, so
the stack is one project with one dependency graph, split into fragments you can actually read:

```text
docker-compose.yml            networks, volumes, secrets, includes
├── compose/01-core.yml           Traefik, socket proxy, PostgreSQL, Redis, landing page
├── compose/02-iam.yml            Keycloak, oauth2-proxy, Vault, and their provisioning jobs
├── compose/03-observability.yml  Prometheus, Alertmanager, Grafana, Loki, Promtail, cAdvisor, node-exporter
├── compose/04-ai.yml             Ollama, Open WebUI, Qdrant
├── compose/05-platform.yml       Gitea, MinIO, and their provisioning jobs
└── compose/06-tools.yml          Portainer, pgAdmin, Adminer, Watchtower
```

---

## Services

Full generated catalogue, including images, networks and privileges:
**[`docs/SERVICES.md`](docs/SERVICES.md)** (`make docs` regenerates it from the compose project).

| Service | URL | What it is |
| --- | --- | --- |
| **Landing page** | <https://lab.localhost> | Index of every service, with live status |
| **Traefik** | <https://traefik.lab.localhost> | Edge router. Discovers services automatically; terminates TLS |
| **Keycloak** | <https://keycloak.lab.localhost> | Identity provider. OIDC and SAML, with a seeded demo realm |
| **oauth2-proxy** | <https://oauth.lab.localhost> | Traefik forward-auth against Keycloak (Prometheus, Alertmanager, Traefik UI) |
| **Vault** | <https://vault.lab.localhost> | Secrets management, dynamic credentials, encryption as a service |
| **Grafana** | <https://grafana.lab.localhost> | Dashboards. Datasources and panels provisioned from files |
| **Prometheus** | <https://prometheus.lab.localhost> | Metrics collection and alert rule evaluation (Keycloak forward-auth) |
| **Alertmanager** | <https://alertmanager.lab.localhost> | Alert routing, grouping and inhibition (Keycloak forward-auth) |
| **Open WebUI** | <https://chat.lab.localhost> | Chat interface for the local models |
| **Ollama** | <https://ollama.lab.localhost> | Local LLM runtime and API |
| **Gitea** | <https://git.lab.localhost> | Git hosting with issues, pull requests and CI |
| **MinIO** | <https://minio.lab.localhost> | Object storage console (S3 API at `s3.lab.localhost`) |
| **Portainer** | <https://portainer.lab.localhost> | Container management and troubleshooting. User `admin`; the password is generated by `make secrets` (shown by `make creds`); see [Credential handling](docs/security.md#credential-handling). |
| **pgAdmin** | <https://pgadmin.lab.localhost> | PostgreSQL console, pre-connected to all three databases |
| **Adminer** | <https://adminer.lab.localhost> | Lightweight database client |
| **Qdrant** | <https://qdrant.lab.localhost> | Vector database. Optional, `COMPOSE_PROFILES=qdrant` |

### Host ports

The lab binds five ports on your machine, and no more. Everything else is reachable only through Traefik.

| Port | Service | Bound to | Why |
| --- | --- | --- | --- |
| `80` | Traefik | all interfaces | HTTP |
| `443` | Traefik | all interfaces | HTTPS |
| `5432` | PostgreSQL | `127.0.0.1` only | Local tools: `psql`, DataGrip, migrations |
| `6379` | Redis | `127.0.0.1` only | Local tools: `redis-cli` |
| `2222` | Gitea SSH | all interfaces | `git clone ssh://`. Cannot be routed by an HTTP proxy |

Change any of them in `.env` (`LAB_HTTP_PORT`, `LAB_HTTPS_PORT`, `POSTGRES_PORT`, `REDIS_PORT`,
`GITEA_SSH_PORT`) if something already has them.

### Credentials

```bash
make creds
```

Reads the live values out of `.env` and the selected Docker-secret directory, and flags in red anything
still using a shipped default. Nothing is duplicated into documentation that could drift.

The Keycloak realm is seeded with four demo users that share one password, modelling an access-control
scenario rather than four identical accounts:

| User | Group | Roles | Represents |
| --- | --- | --- | --- |
| `alice` | Platform Engineering | `platform-admin`, `developer`, `ai-user` | Runs the infrastructure |
| `bob` | Application Engineering | `developer`, `ai-user` | Builds on it |
| `carol` | Security | `security-analyst`, `auditor`, `ai-user` | Reviews it |
| `dave` | Contractors | `contractor` | External, deliberately minimal access |

Roles are granted to *groups*, and users join groups. Nobody holds a role directly. That indirection is
the whole point of RBAC, and it is what the Joiner/Mover/Leaver demo on the [roadmap](#roadmap) automates.

---

## Commands

`make` on its own prints all of them.

| Command | Does | Without `make` |
| --- | --- | --- |
| `make up` | Start the lab, generating credentials on first run | `docker compose up -d` |
| `make down` | Stop everything, **keep all data** | `docker compose down` |
| `make restart` | Restart all, or one `SERVICE=` | `docker compose restart` |
| `make clean` | Delete every volume, asks first | `docker compose down -v` |
| `make logs` | Follow logs, all or one `SERVICE=` | `docker compose logs -f` |
| `make ps` | Container status | `docker compose ps` |
| `make health` | Containers, provisioning jobs and HTTP routes | `bash scripts/health-check.sh` |
| `make creds` | Print every URL and credential | `bash scripts/show-credentials.sh` |
| `make secrets` | Generate random credentials | `bash scripts/generate-secrets.sh` |
| `make backup` | Snapshot databases and volumes | `bash scripts/backup.sh` |
| `make restore` | Restore a backup, newest by default | `bash scripts/restore.sh` |
| `make update` | Pull newer images and recreate what changed | `docker compose pull --ignore-buildable && docker compose build minio minio-init && docker compose up -d` |
| `make validate` | Everything CI checks, locally | `bash scripts/validate.sh` |
| `make python-check` | Lint, type check and unit test the engine (no lab needed) | `bash scripts/check-python.sh` |
| `make docs` | Regenerate the catalogue and dependency graph | `bash scripts/generate-docs.sh` |
| `make shell SERVICE=x` | Shell inside a container | `docker compose exec x sh` |
| `make https-on` / `off` | Toggle the HTTP→HTTPS redirect | n/a |
| `make jml-join` | Provision an identity everywhere | `bash scripts/jml.sh join …` |
| `make jml-move` | Change role profile, with an access diff | `bash scripts/jml.sh move …` |
| `make jml-leave` | Offboard and revoke access everywhere | `bash scripts/jml.sh leave …` |
| `make jml-show` | Print effective access across services | `bash scripts/jml.sh show …` |
| `make jml-test` | Run the identity test suites | `bash scripts/test-identity.sh` |
| `make rbac-show` | Effective access for one identity, with reasons | `bash scripts/rbac.sh show …` |
| `make rbac-diff` | What one identity can reach that another cannot | `bash scripts/rbac.sh diff …` |
| `make rbac-who-can` | Every identity that can reach a resource | `bash scripts/rbac.sh who-can …` |
| `make access-review-create` | Open a campaign and snapshot access | `bash scripts/access-review.sh create …` |
| `make access-review-decide` | Approve or revoke one reviewed entitlement | `bash scripts/access-review.sh decide …` |
| `make access-review-remediate` | Act on revoke decisions (the only mutating campaign command) | `bash scripts/access-review.sh remediate …` |
| `make access-review-complete` | Close a campaign | `bash scripts/access-review.sh complete …` |
| `make scim-token` | Print a short-lived SCIM bearer token | `bash scripts/scim.sh token` |
| `make scim-status` | Show provisioning state and pending retries | `docker compose exec … scim_worker.py status` |
| `make scim-test` | Test SCIM CRUD and downstream propagation | `bash scripts/test-identity.sh scim` |
| `make scim-conformance` | Run the published SCIM compliance suite | `bash scripts/scim-conformance.sh` |

**Variables:** `GPU=1` (NVIDIA passthrough for Ollama), `PROFILES=qdrant,watchtower`,
`SERVICE=<name>`, `BACKUP=<timestamp>`, `FORCE=1`, `USER=`/`ROLE=`/`FROM=`/`TO=` for the `jml-*` targets.

---

## Identity lifecycle

The realm models RBAC. These commands cover what happens to it over time:
onboarding, role changes and offboarding.

```bash
make jml-join  USER=erin ROLE=developer     # provision across Keycloak, Vault, Gitea
make jml-move  USER=erin FROM=developer TO=security   # with a before/after access diff
make jml-leave USER=erin                    # revoke everywhere, including live sessions
```

Four role profiles ([`identity/profiles.json`](identity/profiles.json)) map onto the
groups the realm already has. Authorization stays group-based. The engine never
grants a role directly to a user.

| Flow | What it does |
| --- | --- |
| **Joiner** | Creates the Keycloak user and group membership, a Vault `userpass` identity bound to one policy, and a Gitea account and team. Idempotent: a second run reports `UNCHANGED` and never resets a password |
| **Mover** | Removes obsolete access *before* adding new access, so entitlements cannot accumulate, then prints a diff resolved from live API reads |
| **Leaver** | Disables (never deletes) both accounts, revokes sessions and refresh tokens, deletes the Vault identity and revokes its outstanding leases, and transfers owned repositories to a custody account instead of orphaning them |

Every run writes a redacted JSON record to `artifacts/identity/<user>/`.

### RBAC simulator: what can this person reach?

```bash
make rbac-show    USER=erin                              # effective access, with reasons
make rbac-diff    USER=alice OTHER=bob                   # what one has that the other does not
make rbac-who-can PERMISSION=vault:secret/data/security/*  # reverse lookup
```

Read-only. It resolves live state instead of restating configuration. Vault
policy documents are fetched and parsed into the paths they actually grant,
Grafana's role is computed from the deployment's own `role_attribute_path`, and
every grant says whether it is direct, group-inherited or derived.

It also compares actual access against what the role profile expects and reports
the difference as drift: an extra Gitea team, an unexpected Vault policy, an
entitlement that survived an offboarding. Services with no identity integration
are labelled as such, not reported as "no access".

Revocation behaviour is documented precisely. Refresh tokens are invalidated
immediately, and the access token is rejected by anything that consults Keycloak.
A resource server validating a JWT purely offline would still accept it until
`exp`, bounded to 300 seconds by the realm's `accessTokenLifespan`.

### Access review campaigns

```bash
make access-review-create   NAME=quarterly-q3 SCOPE=all       # snapshot, built on the simulator above
make access-review-decide   CAMPAIGN=<id> USER=erin ENTITLEMENT="Gitea:team security" DECISION=revoke
make access-review-remediate CAMPAIGN=<id>                    # only command that changes live access
make access-review-complete CAMPAIGN=<id>
```

Governance, not just a report. A campaign snapshots entitlements once, at
creation, so later access changes never silently rewrite what was reviewed.
Every item starts `UNDECIDED`, an explicit value, not an absence of one, and a
campaign refuses to close with items still undecided unless the operator
deliberately forces it. `REVOKE` is a decision, not a mutation: nothing about
Keycloak, Vault or Gitea changes until `access-review-remediate` runs, and that
command reuses the exact same adapter methods the JML commands use, then
verifies each removal against a fresh read rather than trusting its own report
of success. Seeded demo identities can be reviewed but never mutated.

### SCIM provisioning

Keycloak exposes an authenticated SCIM 2.0 endpoint for external identity
clients. Add an identity to `/SCIM Managed` plus one role-profile group to
propagate its account and access into Gitea and Grafana. The ownership group
keeps SCIM automation separate from JML and access-review remediation.

```bash
make scim-token       # short-lived bearer token
make scim-status      # reconciliation state and retries
make scim-test        # live endpoint and downstream checks
```

`make jml-test` runs 430 checks across five suites against the live lab. Live
authorization, remediation and SCIM propagation assertions use the real
services; controlled adapter failures prove partial failures remain visible
without reporting false success.

**→ [docs/identity-governance.md](docs/identity-governance.md)** for the full model,
security implications and limitations.

---

## Configuration

Everything lives in one file, `.env`. Generate it from the annotated template:

```bash
make secrets            # or: bash scripts/generate-secrets.sh
```

It keeps an existing `.env` as it is. If you copy `.env.example` by hand instead, replace every
`CHANGEME_*` value before starting; the lab refuses to start with a placeholder.

Highlights:

| Variable | Default | Notes |
| --- | --- | --- |
| `LAB_DOMAIN` | `lab.localhost` | Every service is published at `<name>.$LAB_DOMAIN`. Point it at a real domain for a remote deployment. Keycloak's redirect URIs are rewritten to match automatically |
| `LAB_HTTP_PORT` / `LAB_HTTPS_PORT` | `80` / `443` | Change if something already owns them |
| `LAB_FORCE_HTTPS` | `false` | Off so the first run is not a wall of certificate warnings |
| `COMPOSE_PROFILES` | *(empty)* | `qdrant`, `watchtower` |
| `OLLAMA_DEFAULT_MODELS` | `llama3.2:1b` | Comma-separated. Small by default (~1.3 GB) so the lab is usable in minutes |
| `PROMETHEUS_RETENTION_TIME` | `15d` | Also bounded by size, which matters more on a laptop |
| `LOKI_RETENTION_PERIOD` | `168h` | |
| `GRAFANA_OIDC_ENABLED` | `false` | Set `true` to sign in to Grafana through Keycloak |

### GPU

```bash
make up GPU=1
```

Requires an NVIDIA GPU and the
[Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html).
Layers [`compose/overrides/gpu.yml`](compose/overrides/gpu.yml), which also raises the model keep-alive,
with a GPU, keeping a model resident is cheap and reloading is the expensive part.

---

## Security

This is a **development lab**, not a production deployment, and it is explicit about the difference.
[`docs/security.md`](docs/security.md) is the full threat model. The short version:

### What it does properly

- **Network segmentation.** Five networks. The database and Docker API planes are `internal: true`
  and have no route to the internet
- **No raw Docker socket for Traefik.** A [read-only socket proxy](compose/01-core.yml) exposes only the
  endpoints service discovery uses, with `POST` denied entirely. A fully compromised Traefik cannot start
  a container
- **Docker secrets** for the images with real `_FILE` support. Credentials do not appear in
  `docker inspect`, the process table or shell history
- **Non-root containers** wherever the image allows: Traefik (`1000`), oauth2-proxy (`2000`), Prometheus (`65534`), Alertmanager (`65534`),
  Grafana (`472`), Loki (`10001`), Gitea (`1000`), nginx (unprivileged variant)
- **`no-new-privileges`** on every container except cAdvisor, which is privileged and does not set it; a read-only root filesystem on the landing page
- **Per-service database roles.** Keycloak and Gitea each get their own PostgreSQL login, scoped to
  their own database, created with `NOCREATEDB NOCREATEROLE NOSUPERUSER`
- **Least-privilege Vault policies**, including an explicit `deny` on audit-device paths for the
  administrator policy, so an operator cannot erase their own trail
- **Forward-auth** for Prometheus, Alertmanager and the Traefik dashboard via oauth2-proxy and Traefik ForwardAuth (Keycloak OIDC; on by default)
- **Security headers** on every routed service. **Rate limiting** is on every Traefik router except the MinIO S3 API (`s3.lab.localhost`), which uses security headers only
- **Generated credentials.** 32 characters of CSPRNG output per service
- **CI security scanning.** Secret scanning over full history, image CVEs and configuration checks

### What is not production-grade

| | Why it is fine here | What production needs |
| --- | --- | --- |
| Vault runs in **dev mode** | In-memory, auto-unsealed, one root token. Appropriate for a lab you rebuild daily | Durable storage, real unseal key shares, no root token in circulation |
| Keycloak runs `start-dev` | Avoids a multi-step certificate exercise on `localhost`; persistence is still PostgreSQL | `start --optimized` with a real hostname and certificate |
| **Self-signed TLS** | HTTPS works with zero setup | A real certificate. See below |
| **Portainer holds the Docker socket** | You cannot debug a lab you cannot exec into | Restricted access, or drop it |
| **cAdvisor is privileged** | It genuinely needs cgroup access to produce container metrics | Same, but treat the host as inside the trust boundary |
| File secret placeholders are **in this repo** | `secrets/*.txt` let Compose parse with no prior step; every `.env` credential has no fallback and must be generated | `make secrets`, always |

> **Warning**
> Do not expose this lab to the internet as-is. Ports 80, 443, and 2222 already bind all interfaces, not localhost only. If you need it on a network you do not trust,
> read [`docs/security.md`](docs/security.md) first. At minimum you need real certificates, generated
> credentials, `LAB_FORCE_HTTPS=true`, keep forward-auth on (the default), and protect or remove Portainer.

### Trusted local HTTPS (Windows)

The lab works immediately with a browser warning. To remove it, and make the landing-page status dots
accurate, give the browser a locally trusted certificate once. Open **PowerShell** in the cloned
`lab-in-a-box` folder and paste these commands, one at a time:

```powershell
winget install FiloSottile.mkcert
```

Close and reopen PowerShell, then run:

```powershell
.\scripts\enable-local-tls.ps1
docker compose up -d --force-recreate traefik
```

Refresh <https://lab.localhost>. The browser should no longer warn, and the landing page should report
**13/13 enabled services reachable**. Qdrant is shown separately as an optional disabled service; enable
the `qdrant` profile when you want to use it.

This script installs a local development CA only for the current computer, creates a certificate for
`lab.localhost` and `*.lab.localhost`, and writes its certificate, private key, and Traefik configuration
to Git-ignored paths. Nothing sensitive is committed or sent anywhere.

### Trusted local HTTPS (macOS and Linux)

Install [mkcert](https://github.com/FiloSottile/mkcert), then run:

```bash
mkcert -install
mkcert -cert-file configs/traefik/certs/cert.pem \
       -key-file configs/traefik/certs/key.pem \
       "*.lab.localhost" lab.localhost
cat > configs/traefik/dynamic/local-certificate.yml <<'EOF'
tls:
  certificates:
    - certFile: /etc/traefik/certs/cert.pem
      keyFile: /etc/traefik/certs/key.pem
EOF
docker compose up -d --force-recreate traefik
```

The locally generated certificate files and `local-certificate.yml` are ignored by Git.

---

## Observability

Grafana comes up already populated. There is no datasource to add and no dashboard to import.

| Dashboard | Shows |
| --- | --- |
| **Lab Overview** | CPU, memory, network and disk per container; restart counts; host resources; recent errors |
| **Lab Logs** | Log volume by service, error and warning rates, and a filterable log explorer |
| **Lab Edge** | Request rate, latency percentiles and status codes per routed service, plus identity events |
| **Identity Audit Trail** | Authentication failures, Keycloak admin changes, Vault secret access and the correlated evidence stream |

Nine Prometheus rules cover availability, saturation and the edge. Two Loki
rules detect repeated login failures and privileged Vault policy changes. Every
rule carries a description and a `runbook_url`. Alertmanager groups by category
and severity, inhibits container noise when the host is out of memory, and
delivers to an in-lab webhook sink by default.

Logs are collected through the Docker API rather than by tailing host paths, which is why log collection
works identically on Linux, macOS and Windows. Details, plus how to enable Vault metrics and move Loki's
chunks into MinIO, are in [`docs/observability.md`](docs/observability.md).

---

## AI

Open WebUI is wired to Ollama on first boot, and a model is downloaded automatically. The default is
small by default (`llama3.2:1b`, about 1.3 GB) so the lab is usable within minutes rather than after a
20 GB download.

Bigger models are one variable away:

```bash
# .env
OLLAMA_DEFAULT_MODELS=llama3.1:8b,mistral:7b,gemma2:9b
```

Then `docker compose up -d ollama-init`.

### Prompts worth trying

The point of running an LLM *next to* your infrastructure is that you can paste the infrastructure into it.

```text
Explain what this Docker Compose stack does, service by service, and identify
which containers hold the most privilege.
```

```text
Here are the last 200 lines of my Keycloak container logs. Summarise what
happened, and tell me whether any of it indicates a real problem.
```

```text
Review these Traefik middleware definitions. What attacks do they mitigate,
and what do they not cover?
```

```text
Given this Vault policy, what could a holder of this token actually do that
the author probably did not intend?
```

A larger set covering infrastructure documentation, incident triage and security review, with notes on
where small models fall down, is in [`docs/ai-prompts.md`](docs/ai-prompts.md).

---

## Backups

```bash
make backup                          # → backups/20260803-141500/
make restore                         # restore the newest
make restore BACKUP=20260803-141500  # or a specific one
```

PostgreSQL is captured with `pg_dumpall`, not by copying its files. Copying a running database's data
directory produces a backup that restores into a corrupt cluster. Everything else is a tar of the named
volume, taken read-only, while the lab keeps running.

Model weights, Prometheus data and Loki chunks are excluded on purpose: large, and either re-downloadable
or stale on restore. The manifest in each backup says what was captured and what was not.

**Credentials are not included.** Back up `.env` and `secrets/local/` separately, somewhere appropriate
for secret material.

---

## Troubleshooting

`make health` first. It checks containers, provisioning jobs and HTTP routes separately, so it usually
tells you which of the three is wrong.

<details>
<summary><strong>A service shows 502 in the browser</strong></summary>

It is still starting. Keycloak runs database migrations on first boot and Open WebUI downloads an
embedding model; both take a minute or two. `make health` distinguishes "starting" from "unhealthy".

</details>

<details>
<summary><strong>Port 80 or 443 is already in use</strong></summary>

```bash
# .env
LAB_HTTP_PORT=8080
LAB_HTTPS_PORT=8443
```

Then `make restart`. The landing page derives every link from the address you visit it on, so the
generated URLs follow automatically.

</details>

<details>
<summary><strong><code>*.lab.localhost</code> does not resolve</strong></summary>

Rare, but some corporate DNS setups intercept it. Add entries to your `hosts` file, or set `LAB_DOMAIN`
to something you control.

</details>

<details>
<summary><strong>A credential does not work</strong></summary>

Almost always: `.env` was regenerated after the service already stored the old password in its volume.
`make clean && make up` fixes it. `make creds` shows what the lab currently believes.

</details>

<details>
<summary><strong>Everything is slow</strong></summary>

Check Docker's memory allocation. 8 GB is the floor, and Ollama plus Keycloak will use most of it.
Stopping the AI stack (`docker compose stop ollama open-webui`) frees the largest consumer.

</details>

More, including how to read the init-job logs and what each provisioning script actually does, in
[`docs/troubleshooting.md`](docs/troubleshooting.md).

---

## Roadmap

| Version | Theme | Highlights |
| --- | --- | --- |
| **v1** | Foundation ✅ | The stack you are reading about |
| **v2** | Identity governance ✅ | v2-1 JML ✅ · v2-2 RBAC ✅ · v2-3 access reviews ✅ · v2-4 SCIM ✅ · v2-5 audit pipeline ✅ · v2-6 Alertmanager ✅ · v2-7 forward-auth ✅ |
| **v3** | Infrastructure as code | Terraform and Ansible deployments, a Kubernetes edition, AWS/Azure/GCP targets |
| **v4** | AI operations | Log analysis, incident response copilot, automatic infrastructure documentation, RAG over your own runbooks |
| **v5** | Homelab operations | Backup verification, external uptime monitoring and resource presets |

**v2 roadmap work is complete (7/7).** Identity lifecycle automation, RBAC
simulation, access review campaigns, SCIM provisioning, the identity audit
pipeline, Alertmanager and forward-auth for Prometheus / Alertmanager / Traefik
have shipped in [v2.0.0](https://github.com/chriswayneh/lab-in-a-box/releases/tag/v2.0.0).
See
[Identity lifecycle](#identity-lifecycle) above, or
[`docs/identity-governance.md`](docs/identity-governance.md) for the full model.
For a reviewer-friendly walkthrough, use the [10-minute demo](docs/demo.md).
Screenshots in this README were captured from the local lab (see
[`screenshots/README.md`](screenshots/README.md) for capture instructions).

Full detail, including ready-to-file issues with acceptance criteria, is in
[`roadmap/`](roadmap/README.md).

---

## Contributing

Contributions are welcome, especially dashboards, hardening and documentation fixes where
something was unclear.

Start with [`CONTRIBUTING.md`](CONTRIBUTING.md). The short version: run `make validate` before opening a
pull request, and if you add a service, give it a healthcheck.

### Setting this up as your own

Two placeholders need replacing after you fork:

1. The owner in [`.github/CODEOWNERS`](.github/CODEOWNERS) → your GitHub username, if you fork the project
1. `OWNER` in the clone URLs and badge links in this README and
   [`.github/ISSUE_TEMPLATE/config.yml`](.github/ISSUE_TEMPLATE/config.yml)

---

## License

Licensed under the MIT License. Use it, fork it, modify it, or build something of your own. See [LICENSE](LICENSE) for the terms.

---

If this project helped you, a ⭐ is appreciated.

### Built with

[Traefik](https://traefik.io) ·
[PostgreSQL](https://www.postgresql.org) ·
[Redis](https://redis.io) ·
[Keycloak](https://www.keycloak.org) ·
[Vault](https://www.vaultproject.io) ·
[Prometheus](https://prometheus.io) ·
[Alertmanager](https://prometheus.io/docs/alerting/latest/alertmanager/) ·
[Grafana](https://grafana.com) ·
[Loki](https://grafana.com/oss/loki/) ·
[Ollama](https://ollama.com) ·
[Open WebUI](https://openwebui.com) ·
[Gitea](https://about.gitea.com) ·
[MinIO](https://min.io) ·
[Qdrant](https://qdrant.tech) ·
[Portainer](https://www.portainer.io) ·
[pgAdmin](https://www.pgadmin.org) ·
[Adminer](https://www.adminer.org)
