# Clavuma

**AI chat where you control the key.**

Clavuma is an open-source, multi-provider AI chat service built on a single premise: the platform should never need to hold your API key to work well. Bring your own Anthropic, OpenAI, or Google Gemini key. Choose how it's handled. Verify everything.

> **Status: Pre-development.** Architecture is finalised; no code has been committed yet. This README describes what Clavuma will be, not what currently runs.

---

## The problem

Every mainstream AI chat interface asks you to either accept managed access — handing control of your API key, conversations, and usage to the provider — or self-host an open-source alternative, which requires your own infrastructure and ongoing maintenance.

Clavuma sits in the middle: a hosted, polished service with full cross-device sync, where the platform operates without ever needing permanent custody of your key.

---

## How it works

When you set up your API key, you choose one of three security modes. Each is an explicit trade-off between isolation and convenience — not a hidden default.

| | Super Safe | Paranoid *(default)* | Standard |
|---|---|---|---|
| Key stored | Device only | Device only | Backend (encrypted) |
| API call origin | Your device | Backend (key passed per-call) | Backend |
| Cross-device sync | — | ✓ | ✓ |
| Backend ever sees key | Never | Transiently (~1–3 s, in-memory) | At rest, encrypted |
| Best for | Maximum isolation | Privacy + full sync | Teams, convenience |

**Paranoid Mode is the default.** Your key lives on your device and is passed to the backend only for the duration of a single API call — never written to disk or database. If you want zero backend contact with your key, Super Safe Mode routes all API calls directly from your browser or device.

No mode is misrepresented. The architecture documentation describes exactly what happens to key material at every point in each flow.

---

## Features (planned for MVP)

- Real-time streaming responses
- Conversation history with cross-device sync
- Model selection per conversation
- Message editing and response regeneration
- Conversation search and archiving
- Auto-generated conversation titles
- Markdown and code block rendering
- Session drop recovery (Paranoid and Standard modes)
- Web app (PWA), with iOS and Android apps post-MVP

---

## Security model

The entire codebase — application, backend, and infrastructure configuration — will be published here. Trust is earned through verifiability, not through claims.

**What the platform stores:** conversation content (required for sync) and, in Standard Mode only, your encrypted API key. Conversation content without key material is a separate and lower risk category; it is documented as such in the threat model.

**Known gaps being addressed before launch:**

| Priority | Gap | Status |
|---|---|---|
| Critical | Swap and core dump hardening | Open |
| Critical | JWT refresh token storage (HttpOnly cookies) | Open |
| High | IPC transport between main process and KeyHandler | Open |
| High | Supply chain attestation — open-source ≠ verified deployment | Open |
| Medium | Per-user rate limiting on `/invoke` endpoint | Open |
| Post-MVP | Client-side message content encryption | Planned |

These are not discovered after launch. They are documented before a line of code is written because closing them in design costs less than closing them in production.

---

## Tech stack

**Client:** React + TypeScript (Vite), PWA — libsodium for encryption, Argon2id for key derivation, IndexedDB / iOS Keychain / Android Keystore for local key storage.

**Backend:** Node.js with Fastify, PostgreSQL with Drizzle ORM, native WebSockets, JWT via `jose`. KeyHandler runs as an isolated process communicating over a Unix domain socket — key material never crosses into the main application process.

**Providers:** Unified abstraction layer over Anthropic (native SDK), OpenAI-compatible endpoints, and Google Gemini. Adding a provider means one new adapter class; no changes to core chat logic.

**Infrastructure:** Docker, Dokploy, Oracle Cloud (Ubuntu 24, ARM64). Deployment configuration will be published alongside the application code.

---

## Licence

Apache 2.0. See [LICENSE](./LICENSE).

---

## Roadmap

Development is deliberate and not the primary professional commitment. Architecture consultations are complete. Development begins when all pre-build review is finished.

**Post-MVP planned:** file and image attachments, conversation export, Obsidian vault / RAG integration, team and shared workspace features, token usage and cost tracking.

---

## Contributing

Not open for contributions yet — the codebase doesn't exist. Watch this repository for the first commit. Contribution guidelines will be published with the initial release.

---

*Built by [@SonxLv](https://github.com/SonxLv)*
