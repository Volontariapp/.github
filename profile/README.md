<div align="center">

<img src="assets/logo.png" alt="Volontariapp" width="180" />

# Volontariapp

**Connecting volunteers with the organizations that need them.**

[LinkedIn - Victor Agahi](https://www.linkedin.com/in/victor-agahi-49b97b292/) · [LinkedIn - Clément Pasteau](https://www.linkedin.com/in/cl%C3%A9ment-pasteau-489615350/) · [LinkedIn - Victor Giroud](https://www.linkedin.com/in/victor-giroud-99096924b/)

[![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js_24-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![NestJS](https://img.shields.io/badge/NestJS_11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo_54-000020?style=for-the-badge&logo=expo&logoColor=white)](https://expo.dev/)
[![gRPC](https://img.shields.io/badge/gRPC-244C5A?style=for-the-badge&logo=grpc&logoColor=white)](https://grpc.io/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=for-the-badge&logo=neo4j&logoColor=white)](https://neo4j.com/)
[![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/)
[![Datadog](https://img.shields.io/badge/Datadog-632CA6?style=for-the-badge&logo=datadog&logoColor=white)](https://www.datadoghq.com/)
[![Rust](https://img.shields.io/badge/Rust-000000?style=for-the-badge&logo=rust&logoColor=white)](https://www.rust-lang.org/)

</div>

---

## The project

Volontariapp connects **volunteers** with **organizations** that run missions and community events. Volunteers discover events, follow organizations, read a personalized feed, and earn badges and an impact score. Organizers create events, manage attendance and check volunteers in on the day.

The backend is built so that **no user request ever waits on heavy business work**. Every action (create an event, publish a post, upload a picture) answers in milliseconds, while asynchronous pipelines (transactional outbox, BullMQ queues, Redis Streams) do the real work in the background and notify the app over WebSocket when it is done.

## Features

- **Events and attendance**: create, search, register, wishlist, on-site check-in, and end-of-event wrap-up that credits the impact score of every attendee.
- **Live events**: attendees can share their location with the organizer while an event is running, over a dedicated WebSocket channel.
- **Feed and posts**: posts with pictures, comments, likes and follows.
- **Social graph**: follows, attendance and recommendations computed in Neo4j.
- **Personalized ranking (`ms-ranking`)**: a score per user for every event and post, computed in the background. A structural score always runs; on top of it, **Jev**, the language model of TypeSafe AI, can rate how well each candidate matches the user's history. Jev is optional and behind a flag, a circuit breaker and a structural fallback, so ranking never depends on it. Reads are a single indexed query; when nothing is computed yet, the API answers `206 FALLBACK_ACTIVATED` and the app shows the default list.
- **Badges, points and leaderboard**: 13 badges unlocked automatically by domain events, the points they carry, and global, monthly and weekly leaderboards.
- **File storage (`ms-storage`)**: the app uploads pictures straight to S3 with a presigned URL, into a private quarantine. A ClamAV scan and a re-encoding step run before a file can be attached; business services only store file ids.
- **Two-phase account deletion**: the `user.deleted` event fans out to every domain (posts, events, social graph, files, ranking), and the account is purged only once every domain has confirmed.

## Architecture overview

> **Full documentation (C4 model)**: [`Volontariapp/docs`](https://github.com/Volontariapp/docs): [C1 System Context](https://github.com/Volontariapp/docs/blob/main/architecture/C1-System-Context.md) · [C2 Containers](https://github.com/Volontariapp/docs/blob/main/architecture/C2-Containers.md) · [C3 Async Patterns & Flows](https://github.com/Volontariapp/docs/blob/main/architecture/C3-Async-Patterns-And-Flows.md) · [C4 Deployment & Infrastructure](https://github.com/Volontariapp/docs/blob/main/architecture/C4-Deployment-And-Infrastructure.md) · [Monorepo Structure & NPM](https://github.com/Volontariapp/docs/blob/main/architecture/Monorepo-Structure.md)

```mermaid
flowchart TD
    user(["Volunteer / Organizer<br/>(nativapp)"]) -- "HTTPS & WSS" --> gw["API Gateway"]
    user -- "Direct upload<br/>(presigned URL)" --> s3[("S3 / MinIO")]

    subgraph sync ["Synchronous (gRPC)"]
        gw --> ms_user["ms-user"]
        gw --> ms_event["ms-event"]
        gw --> ms_post["ms-post"]
        gw --> ms_social["ms-social (Neo4j)"]
        gw --> ms_storage["ms-storage"]
        gw --> ms_ranking["ms-ranking"]
    end

    gw -- "proxy" --> ws["ws-service"]
    ms_storage --- s3

    subgraph async ["Asynchronous (event-driven)"]
        ob["outbox-runners"] --> redis[("Redis: queues & streams")]
        wk["workers-runners<br/>(scan, ranking...)"] --> redis
        pp["post-processors-runner"] --> redis
        redis --> ws
    end

    wk -- "antivirus" --> clam["ClamAV"]
    wk -- "semantic scoring<br/>(optional)" --> jev["Jev (TypeSafe AI)"]

    ms_user -.-> ob
    ms_event -.-> ob
    ms_post -.-> ob
    ms_social -.-> ob
    ms_storage -.-> ob
    ms_ranking -.-> ob
```

- **One repository, one process, one database per domain**: `ms-user`, `ms-event`, `ms-post`, `ms-social`, `ms-storage` and `ms-ranking` each have their own PostgreSQL database (Neo4j for the social graph) and their own outbox, worker and post-processor daemons. No database is shared; **Redis** is the only broker.
- **Transactional outbox**: every business write commits together with its outbox row (`jobs_outbox` or `event_queue`) in the same SQL transaction, so no message is ever lost.
- **Scatter-gather**: one action can start several independent tasks in parallel; `ws-service` gathers their results and notifies the app once everything succeeded, and compensating sagas undo the steps that did if one fails.
- **Secure by default**: no microservice is reachable from the Internet. The API Gateway checks the user's JWT and mints a signed internal token that every gRPC call must carry.
- **GitOps**: production runs on Kubernetes (K3s), declared in [`deploy`](https://github.com/Volontariapp/deploy) and synced by ArgoCD, with PSA Restricted pods, Sealed Secrets and default-deny network policies.

## Tech stack

| Layer | Technologies |
| :--- | :--- |
| Mobile app | React Native 0.81, Expo SDK 54, React 19, TanStack Query, React Hook Form, Zod, Socket.IO |
| Backend | Node.js 24, NestJS 11, TypeScript, TypeORM, DDD and CQRS |
| Communication | gRPC and Protocol Buffers (contracts checked by Buf), WebSocket (Socket.IO) |
| Data | PostgreSQL 16 with PostGIS (one database per service), Neo4j 5 (social graph), Redis (BullMQ and Streams) |
| Files | S3 (MinIO), presigned URLs, ClamAV, image re-encoding |
| AI | Jev by TypeSafe AI for optional semantic ranking |
| Infrastructure | Kubernetes (K3s), ArgoCD, Kustomize, Traefik, cert-manager, Sealed Secrets |
| Observability | OpenTelemetry, Datadog, shared logger with automatic PII masking |
| CI/CD | Reusable GitHub Actions workflows ([`ci-tools`](https://github.com/Volontariapp/ci-tools)), Yarn 4, Changesets |

## AI-assisted development

The team works with AI coding agents (Claude Code, Cursor, Antigravity). To let them navigate twenty repositories without flooding their context, the workspace exposes code-graph tools over the **Model Context Protocol (MCP)**:

- [**`mcp-meta-indexer`**](https://github.com/Volontariapp/mcp-meta-indexer): an MCP server written in **Rust**, kept in sync with the code by a `git-sync` sidecar. It answers code searches with Tree-sitter extracts, resolves who imports a package, maps asynchronous flows and gRPC calls, and searches the architecture docs.
- **`mesh-mcp`**: a local analyzer configured in [`meta`](https://github.com/Volontariapp/meta) (`.agents/mesh-mcp.toml`) that indexes every cloned repository into one graph of packages, gRPC contracts and event flows (`smart_search`, `find_dependents`, `analyze_impact`, `analyze_grpc`, `diff_mesh`, `search_docs`, `visualize_mesh`).

Agents also follow **skills** versioned in `meta` (`.agents/skills/volontariapp-*`), playbooks that a learning loop keeps in step with the code.

## Repositories

### Documentation and AI tooling
| Repository | Role |
|---|---|
| [**docs**](https://github.com/Volontariapp/docs) | C4 architecture documentation and design records per feature (ranking, storage, badges, account deletion, live events). |
| [**mcp-meta-indexer**](https://github.com/Volontariapp/mcp-meta-indexer) | Rust MCP server for AST indexing and causal analysis of the codebase. |

### Entry points
| Repository | Role |
|---|---|
| [**nativapp**](https://github.com/Volontariapp/nativapp) | Mobile app for iOS and Android (React Native, Expo SDK 54). |
| [**api-gateway**](https://github.com/Volontariapp/api-gateway) | Single HTTP/REST entry point: JWT checks, internal token, gRPC routing, WebSocket proxy. |
| [**ws-service**](https://github.com/Volontariapp/ws-service) | Real-time WebSocket service (scatter-gather notifications, live events). |

### Domain microservices (gRPC)
| Repository | Role |
|---|---|
| [**ms-user**](https://github.com/Volontariapp/ms-user) | Identity, profiles, badges, points, leaderboard and account deletion. |
| [**ms-event**](https://github.com/Volontariapp/ms-event) | Events, missions and registrations (core domain). |
| [**ms-post**](https://github.com/Volontariapp/ms-post) | Feed, posts and comments. |
| [**ms-social**](https://github.com/Volontariapp/ms-social) | Social graph on Neo4j: follows, attendance, recommendations. |
| [**ms-storage**](https://github.com/Volontariapp/ms-storage) | Files: presigned URLs, quarantine, metadata, attachment. |
| [**ms-ranking**](https://github.com/Volontariapp/ms-ranking) | Personalized ranking of events and posts. |

### Asynchronous runners
| Repository | Role |
|---|---|
| [**outbox-runners**](https://github.com/Volontariapp/outbox-runners) | Daemons that move outbox rows from PostgreSQL to Redis, one per domain. |
| [**workers-runners**](https://github.com/Volontariapp/workers-runners) | BullMQ workers (file scan, ranking computation with optional Jev scoring, fallbacks...). |
| [**post-processors-runner**](https://github.com/Volontariapp/post-processors-runner) | Redis Streams consumers (saga completion, badges, file attachment, account purge). |

### Tooling and deployment
| Repository | Role |
|---|---|
| [**npm-packages**](https://github.com/Volontariapp/npm-packages) | Monorepo of the shared `@volontariapp/*` packages (contracts, domain logic, utilities). |
| [**proto-registry**](https://github.com/Volontariapp/proto-registry) | Single source of truth for the Protocol Buffers (gRPC) contracts. |
| [**deploy**](https://github.com/Volontariapp/deploy) | GitOps source of truth: Kubernetes (K3s), ArgoCD, cluster security. |
| [**ci-tools**](https://github.com/Volontariapp/ci-tools) | Shared GitHub Actions workflows and the local Docker Compose stack. |
| [**changelog-checker**](https://github.com/Volontariapp/changelog-checker) | CLI that checks versions and changelogs. |
| [**traffic-simulator**](https://github.com/Volontariapp/traffic-simulator) | Synthetic users and live activity across Paris, plus the load ramp used to size the platform. |
| [**meta**](https://github.com/Volontariapp/meta) | Umbrella repository: onboarding, local environment, agent skills and rules. |

## Getting started

To clone every repository and start the full local environment, use the [**meta**](https://github.com/Volontariapp/meta) repository:

```bash
git clone git@github.com:Volontariapp/meta.git
cd meta
./setup.sh   # clones every repository, installs dependencies, keys, local infra and migrations
             # Windows: powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

---

<div align="center">

© EPITA, academic project. All rights reserved.

</div>
