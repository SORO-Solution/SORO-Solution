# SORO Platform Architecture

Welcome to the SORO monorepo ecosystem. SORO is a multi-platform emergency dispatch, community engagement, and legal assistance platform designed for Nigeria. 

This ecosystem is divided into six highly decoupled, independent repositories that share a single source of truth for their data contracts (`soro-types`).

## 🏗️ Repository Architecture

| Repository | Stack | Description |
| :--- | :--- | :--- |
| **[soro-backend](./SORO-Backend)** | Node.js 20, Fastify 4, Socket.io, BullMQ | The central REST API, WebSocket server, and async job processor. Serves all frontend applications. |
| **soro-app** | React Native, Expo | The primary Citizen-facing mobile app (Social feed, SOS dispatch, DMs). |
| **soro-legal** | React Native, Expo | Full legal workflow app for citizens (AI case assessment, demand letters, evidence, lawyer booking). |
| **soro-business** | React Native, Expo | Professional app for Businesses (promotions) and Lawyers (case inbox, consultations). |
| **soro-agency** | Next.js 14 | Government agency web portal for responding to SOS incidents, managing operators, and defining coverage zones. |
| **[soro-types](./SORO-Types)** | TypeScript | Zero-runtime shared contract containing Drizzle ORM schemas, enum constants, and all API/WebSocket payload interfaces. |

## 🔄 Dependency Flow

All four client applications (`app`, `legal`, `business`, `agency`) only interact with `soro-backend` via HTTP REST and WebSockets. They **never** interact directly with the database.

Both the client apps and the backend consume the `@soro/types` package to ensure full end-to-end type safety.

## 🚀 Phases of Execution

The platform is being built progressively over four phases:
- **Phase 0 (Foundation)**: Infrastructure, CI/CD, Auth pipelines, and Core Database schemas.
- **Phase 1 (MVP Core)**: SOS dispatch, basic social feed, push notifications, and the Soro Agency portal.
- **Phase 2 (Commerce)**: Direct messaging (E2E), live location sharing, Soro Business MVP, and Wallet integration.
- **Phase 3 (Legal)**: Soro Legal rollout, Anthropic AI case assessment, lawyer marketplace, and NDPC compliance.
- **Phase 4 (Scale)**: Community leader tiered rewards, advanced analytics, and A/B feature flagging.

## 🔐 Data Privacy & Compliance
Data privacy is central to Soro. All location sharing is explicit, ephemeral, or fuzzy-mapped by default. Deep personal case logs within `soro-legal` are encrypted. Soro adheres to the Nigerian Data Protection Commission (NDPC) standards.
