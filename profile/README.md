# Digital Chokro
**Enterprise Web & Mobile Solutions | Open-Source Tooling | AI Integrations**

We are a software engineering organization specializing in robust digital products, custom internal tooling, and scalable full-stack applications. We bridge the gap between creative product design and cutting-edge software engineering.

---

## What We Build

At Digital Chokro, we develop tailored software solutions designed for high performance, reliability, and edge privacy:
- **Enterprise Web & Desktop Applications:** Scalable systems built with Next.js 15, Laravel 11, SvelteKit 5, Vue 3, Inertia.js, and Tauri 2 (Rust).
- **Cross-Platform Mobile Apps:** High-fidelity applications built with Flutter, Riverpod, and offline-first SQLite architectures.
- **Privacy-First Local AI & Storage:** Edge AI microservices with local Ollama runtimes, SQLite-Vec RAG, and private NAS appliances.
- **Business Management Ecosystems:** Integrated agency portals, automated billing, and secure time-tracking platforms.

---

## Technology Ecosystem

```mermaid
graph TD
    subgraph Clients
        W[Next.js 15 / Vue 3 / SvelteKit 5]
        M[Flutter / Dart Mobile]
        D[Tauri 2 / Rust Desktop]
    end
    
    subgraph Core Backends
        L[Laravel 11 / Inertia]
        N[Node.js / Express / TypeScript]
        P[Python 3.11 Daemons]
    end
    
    subgraph Data & AI Engines
        DB[(PostgreSQL / SQLite WAL)]
        OLAP[(DuckDB / ClickHouse)]
        AI[Local Ollama / sqlite-vec]
    end

    subgraph Infrastructure
        K[Debian 13 Linux / Zswap ZSTD]
        C[Docker Microservices]
        CF[Cloudflare Zero Trust & R2]
    end
    
    W --> L
    W --> N
    M --> L
    D --> L
    N --> AI
    N --> DB
    N --> OLAP
    L --> DB
    P --> AI
```

---

## Featured Open Source Projects

#### 🌟 [AskChokro](https://github.com/digitalchokro/askchokro) (`v2.2.0`)
> The open-source AI Data Engine for Node.js & TypeScript — secure, provider-agnostic natural-language interfaces for SQL databases.
- **Engines Supported**: PostgreSQL, MySQL, SQLite (WAL mode), DuckDB (embedded OLAP), ClickHouse (distributed OLAP), MSSQL.
- **AI Providers**: Local Ollama (100% offline), OpenAI, Anthropic Claude, Google Gemini, Groq, Vertex AI.
- **Enterprise Features**: Real-time Server-Sent Events (SSE) row streaming, dynamic AST multi-tenant scoping (WooCommerce/Dokan), AST SQL injection prevention.
- **Web & Framework Ready**: Drop-in adapters for Next.js App Router, Express, Fastify, Hono, and WordPress.

#### 🎨 [@digitalchokro/tokens](https://github.com/digitalchokro/design-tokens)
> Canonical Design Tokens specification conforming to the Design Tokens Community Group (DTCG) standard.
- Multi-target compiler exporting pure JSON, CSS Custom Properties (`:root` & `.dark`), Tailwind CSS v3 presets, CommonJS, and ES Modules with full TypeScript declarations.
- Powers unified brand palettes, typography, spacing, and elevation across React, SvelteKit 5, Vue 3, and Flutter apps.

#### 🛡️ [dcNAS](https://github.com/digitalchokro/dcnas)
> Private, self-hosted network-attached storage appliance with offline edge AI runtime.
- High-throughput Samba SMB3 file serving, automated Cloudflare R2 backup snapshots via atomic `VACUUM INTO`, and kernel memory optimization via `zswap` with `zstd` compression.

---

### Connect With Us
- **Website:** [digitalchokro.com](https://digitalchokro.com)
- **LinkedIn:** [linkedin.com/company/digitalchokro](https://www.linkedin.com/company/digitalchokro)
- **Facebook:** [facebook.com/digitalchokro](https://facebook.com/digitalchokro)
- **X (Twitter):** [@digitalchokro](https://x.com/digitalchokro)
- **Contact:** hello@digitalchokro.com
- **Lead Engineer:** [Nur Mohammad](https://github.com/imnurmohammad-me)

<br/>
<div align="center">
 <i>Built with pride by the engineering team at Digital Chokro.</i>
</div>
