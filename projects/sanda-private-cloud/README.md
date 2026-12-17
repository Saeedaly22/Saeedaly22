# Sanda Private Cloud

**A small virtualized environment for running a real application stack — from the reverse proxy to the database.**

Sanda is a hands-on private-cloud lab built on **VMware ESXi** and **CentOS Stream 10**. The goal is to understand how application, database, and web-entry services fit together when they run on separate Linux virtual machines.

> This is a personal lab and learning project, not a claim of a production-grade or highly available cloud platform.

## At a glance

| Layer | Implementation |
|---|---|
| Virtualization | VMware ESXi |
| Guest operating systems | CentOS Stream 10 |
| Web entry point | Nginx 1.26.3 |
| Application | Node.js 22.23.2, npm 10.9.8, Express |
| Database | MongoDB 8.0.32 |
| External access during testing | Cloudflare Quick Tunnel |
| Application database | `sanda` |

## The architecture

The environment separates the main responsibilities across three VMs:

```mermaid
flowchart TD
    U["User / Browser"] --> T["Cloudflare Quick Tunnel"]
    T --> N["Nginx Reverse Proxy\n192.168.67.133"]
    N --> A["Application VM\nCentOS Stream 10\n192.168.67.131"]
    A --> D["Database VM\nMongoDB 8.0.32\n192.168.67.132"]
```

- **Nginx VM** — acts as the entry point and reverse proxy.
- **Application VM** — runs the Node.js / Express application.
- **Database VM** — runs MongoDB locally, with the application using the `sanda` database.

The Quick Tunnel was used to provide temporary external access for testing. It should not be confused with a permanent production ingress setup.

## The lab environment

The ESXi host has **8 CPU cores, 16 GB DDR5 RAM, and approximately 150 GB of free storage** at the time of this documentation snapshot.

| VM | Role | Address |
|---|---|---|
| App | Node.js / Express application | `192.168.67.131` |
| DB | MongoDB | `192.168.67.132` |
| Nginx | Reverse proxy / web entry point | `192.168.67.133` |

Per-VM CPU, memory, and disk allocations are intentionally not listed until they are verified from the ESXi inventory.

## What this project explores

- Running multiple Linux servers as separate virtual machines.
- Separating the web entry point, application, and database roles.
- Connecting services over a private network.
- Using Nginx as a reverse proxy.
- Exposing a test service through a temporary Cloudflare tunnel.
- Operating a local MongoDB database for the application.

## Technical notes

The host firewall configuration uses the `public` firewalld zone on interface `ens33`. Exact allowed ports and service rules still need to be captured as part of the network and security review.

No credentials, API keys, payment secrets, or live environment values belong in this repository. The application includes a Stripe integration; its private credentials and deployment configuration are intentionally excluded.

## Explore the documentation

- [Architecture and request flow](docs/architecture.md)
- [Environment and VM inventory](docs/environment.md)
- [Security and operations notes](docs/security-and-operations.md)

## Current scope and next steps

This documentation captures the known lab configuration. The next documentation pass will add verified vSphere resource allocations, network settings, Nginx configuration excerpts, service status checks, and test evidence.

The aim is to show what was actually configured, how the pieces connect, and what was learned — without presenting unverified steps as completed work.
