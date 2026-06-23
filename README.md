# Lynx — High-Throughput Distributed URL Shortener

Lynx is a production-grade URL shortening service engineered to prioritize **sub-10ms redirect latency** and high read-availability. 

Built to mimic enterprise scale, it utilizes a **Cache-Aside (Read-Through) memory pattern** via Redis backed by a horizontally scalable PostgreSQL persistent layer.

## Architectural Highlights

* **O(1) Resolution:** Hot-path redirects hit **Redis** first, bypassing disk I/O entirely. 
* **Cache-Aside Strategy:** On a Redis `MISS`, the application falls back to PostgreSQL, populates the Redis key with a 24h TTL, and serves the client.
* **B-Tree Database Indexing:** The `shortCode` column in PostgreSQL is explicitly indexed to prevent full-table scans during cold-boot lookups.
* **Non-Blocking Write-Behind:** Analytics (click counting) are decoupled from the redirect stream to prevent database write-locks from bottlenecking user traffic.
* **Collision-Resistant Base62 Generation:** Generates $62^6$ (~56.8 Billion) unique hash combinations.

## Tech Stack
* **Runtime:** Node.js / TypeScript
* **Cache:** Redis (ioredis)
* **Database:** PostgreSQL + Prisma ORM
* **Validation:** Zod
* **Infrastructure:** Docker & Docker Compose

## Quickstart (Zero-Config)

Pre-requisite: You must have [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running.

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_GITHUB_USERNAME/lynx-url-shortener.git
   cd lynx-url-shortener