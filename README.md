# discord-rep

> **Describe your community. See it happen.**
> A self-hosted, Discord-style community chat app — servers, channels, DMs, roles, invitations and moderation — built on Next.js Pages Router, tRPC, Neon Postgres and Clerk, deployed to Cloudflare Workers.

[![Next.js](https://img.shields.io/badge/Next.js-16.4.5-FF5A29?style=flat-square)](https://nextjs.org)
[![Node.js](https://img.shields.io/badge/Node.js-26.13.0%20LTS-339933?style=flat-square)](https://nodejs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-7.0.2-3178C6?style=flat-square)](https://www.typescriptlang.org)
[![React](https://img.shields.io/badge/React-19.3.1-61DAFB?style=flat-square)](https://react.dev)
[![CI](https://github.com/f1shyfang/discord-rep/actions/workflows/ci.yml/badge.svg)](https://github.com/f1shyfang/discord-rep/actions/workflows/ci.yml)
[![Live](https://img.shields.io/badge/Live-discord.michaelfeng.me-4C6EF5?style=flat-square)](https://discord.michaelfeng.me)

---

## Demo & Visual Preview

<p align="center">
  <img src="docs/assets/demo.gif" alt="The chat workspace: a server rail, channel list, the #general conversation as messages are typed and sent, a reply from a second member, a reaction, an edited marker, and a typing indicator" width="100%">
  <br>
  <sub><b>▶ Send, reply, react, edit — every read and write authorized per request, with bodies fetched through the API rather than pushed over the event stream.</b></sub>
</p>

<p align="center">
  <sub>Interface walkthrough rendered from the <a href="docs/design/UI-UX.md">UI/UX specification</a> (real layout metrics and palette). For the running app, open <a href="https://discord.michaelfeng.me">discord.michaelfeng.me</a> or run <code>npm run dev:secrets</code>.</sub>
</p>

---

## The Vision

Chat products are trivial to prototype and hard to make trustworthy: the interesting work is not the message bubble, it is who may read it, what survives a delete, and how a client reconnects without leaking history.

**discord-rep** changes the shape of that work:

1. **Authoritative by construction:** Every read and write resolves the user from verified Clerk session data, never from client input. Permissions are layered per channel, invitations are hashed and expiring, and moderation actions leave audit records.
2. **Realtime without trusting the stream:** Server-sent event hints carry no message bodies — only invalidations. Bodies always arrive through independently authorized API reads, with per-conversation monotonic sequencing, reconnect refetch and a five-second polling fallback.
3. **Lifecycle treated as a feature:** Expected-version edits and deletes, nonce-based send idempotency, tombstones, seven-day transactional purge of deleted communities, Clerk-webhook-driven account anonymization and session revocation, plus scheduled encrypted database backups.
4. **Concrete flows:**
   - "Create a server" → atomic creation of owner, `everyone` role, `general` channel, ready for an invitation.
   - "Invite a friend" → exact-handle friend request, canonical DM, history preserved through unfriending.
   - "Undo that" → edit or delete with expected-version checks instead of blind last-write-wins.

Voice channels and user file uploads were deliberately deferred; the UI does not simulate them.

---

## Architecture

```mermaid
flowchart TD
    subgraph Client ["Client — React 19 / Pages Router"]
        UI["Workspace · Conversation · Friends · Settings"]
    end

    subgraph Core ["Application — Next.js 16 on Cloudflare Workers"]
        TRPC["tRPC routers<br/>servers · channels · messages · invites<br/>social · moderation · users · storage"]
        SSE["GET /api/chat-events<br/>SSE invalidation hints"]
        HOOK["POST /api/webhooks/clerk<br/>verified, deduped"]
        AUTH["Clerk session verification<br/>src/proxy.ts"]
    end

    subgraph Data ["Data & Services"]
        PG[("Neon Postgres<br/>Drizzle ORM")]
        R2[("Cloudflare R2<br/>private bucket")]
        CL["Clerk<br/>identity & sessions"]
    end

    subgraph Ops ["Operations"]
        DOP["Doppler<br/>secrets per environment"]
        GH["GitHub Actions<br/>CI · maintenance · encrypted backup"]
    end

    UI -->|tRPC over HTTPS| TRPC
    UI -->|EventSource| SSE
    UI -->|signed PUT / GET| R2
    TRPC --> AUTH
    AUTH --> CL
    TRPC -->|Drizzle over HTTP| PG
    TRPC -->|signed URLs| R2
    SSE -->|authorized deltas| PG
    HOOK -->|deletion · revocation| PG
    CL --> HOOK
    GH --> PG
    DOP --> Core
```

**Trust boundaries.** The client never decides membership or permissions. The tRPC layer verifies the session, validates with Zod, and then authorizes. Postgres holds durable domain records and dedupe state; the event stream is a hint channel, not a source of truth; R2 is private and reachable only through short-lived signed URLs derived from the verified user ID.

---

## Quick start

1. Install Node.js 26.13.0 LTS (`nvm install && nvm use`) and run `npm ci`.
2. Create a Clerk application in the [Clerk Dashboard](https://dashboard.clerk.com), enable your sign-in methods (Google included), and keep the OAuth configuration there rather than in this app.
3. Create a [Neon project](https://console.neon.tech) and a development branch. Put the pooled URL in `DATABASE_URL` and the direct URL in `DIRECT_DATABASE_URL`, both with `sslmode=require`.
4. Install the [Doppler CLI](https://docs.doppler.com/docs/cli), `doppler login`, and create project `discord` with a `dev` config (or update `doppler.yaml`). Add the variables from `.env.example`, then run `doppler setup` here.
5. Run `npm run db:migrate` to apply the committed Drizzle migrations (`0001`–`0005`) to your development branch.
6. Run `npm run dev:secrets`, open [localhost:3000](http://localhost:3000), complete your profile at `/channels/@me`, create a server and invite a second signed-in user.

Clerk, Neon, Doppler and (optionally) R2 resources must exist before a live run. This repository provisions no accounts and contains no credentials.

### Commands

| Command                 | Purpose                                                         |
| ----------------------- | --------------------------------------------------------------- |
| `npm run dev:secrets`   | Start Next.js with Doppler secrets                              |
| `npm run build:secrets` | Build with Doppler secrets                                      |
| `npm run start:secrets` | Run the production build with Doppler secrets                   |
| `npm run db:generate`   | Generate SQL migrations after editing the schema                |
| `npm run db:migrate`    | Apply migrations using Doppler's direct database URL            |
| `npm run db:push`       | Push schema changes directly to a disposable development branch |
| `npm run db:studio`     | Inspect the database with Drizzle Studio                        |
| `npm run typecheck`     | Check TypeScript                                                |
| `npm run lint`          | Run ESLint                                                      |
| `npm test`              | Run Vitest tests                                                |
| `npm run test:coverage` | Run tests with V8 coverage                                      |
| `npm run test:e2e`      | Playwright browser tests against an isolated schema             |
| `npm run check:deployment` | Public HTTPS probes of the deployed instance                 |
| `npm run db:backup`     | Encrypted database backup                                       |

Plain `dev`, `build` and `start` work when a host or shell already injects environment variables; a gitignored `.env.local` is an acceptable local alternative to Doppler.

---

## How the pieces fit

- **API layer:** `src/pages/api` and `src/server/api` own transport, authentication, authorization and Zod validation. Public procedures stay public; protected procedures reject requests without a verified Clerk user ID.
- **Chat domain:** `src/server/chat/` holds core mutation logic, permissions, identity and maintenance; `src/server/db/chat-schema.ts` plus `drizzle/0001`–`0005` define the schema.
- **Service layer:** `src/libs/user/userJobHelper.ts` depends on a small repository interface, so behaviour is testable without the ORM.
- **Data layer:** `src/server/db.ts` connects Drizzle to Neon over HTTP. Interactive transactions would need a WebSocket or PostgreSQL driver.
- **Event stream:** `GET /api/chat-events` emits bounded invalidation hints with JWT lifetime and per-tick authorization; no credential appears in the stream URL.
- **Ownership rule:** Derive user IDs from verified server authentication, never from client input, and scope every read and write to that ID.
- **Errors:** Database failures propagate through tRPC so clients can surface them; they are not hidden behind successful empty results.

### File storage (optional)

`src/server/storage/r2.ts` wraps the S3 SDK for a **private** Cloudflare R2 bucket, loaded lazily so the base app and CI build work without R2 secrets. Set the server-only Doppler variables `R2_ACCOUNT_ID`, `R2_BUCKET_NAME`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, apply `config/r2-cors.example.json` to the bucket's CORS rules, and restart.

| Procedure                   | Input                       | Result                                                      |
| --------------------------- | --------------------------- | ----------------------------------------------------------- |
| `storage.createUploadUrl`   | `{ fileName, contentType }` | `{ key, url, headers, expiresIn }` for a direct browser PUT |
| `storage.createDownloadUrl` | `{ key }`                   | `{ url, expiresIn }` for a private GET download             |
| `storage.deleteObject`      | `{ key }`                   | `{ deleted: true }` after deleting an owned object          |

Keys follow `users/<clerk-user-id>/<random-uuid>/<sanitized-filename>`; foreign prefixes and traversal are rejected, downloads are served as attachments, and URLs expire after five minutes. Upload signatures bind `Content-Type` but do not inspect contents or enforce quotas — add application validation before issuing URLs. Missing configuration returns `PRECONDITION_FAILED` with a setup message.

### Schema changes

Edit `src/server/db/schema.ts`, run `npm run db:generate`, inspect and commit the SQL and metadata in `drizzle/`, then `npm run db:migrate` against an isolated branch. Migrations use the direct URL, runtime queries use the pooled URL, and builds never run migrations automatically. Migration `0001`'s deferred owner-membership constraint and composite index ordering are intentional — preserve them when regenerating.

---

## Deployment

The app is deployed on Cloudflare Workers at [discord.michaelfeng.me](https://discord.michaelfeng.me) using `cloudflare.config.ts` and the vinext production bundle. Production secrets live in Doppler project `discord`, config `prd`; Clerk webhooks and daily GitHub Actions cleanup are enabled.

Subsequent releases: apply reviewed migrations separately, build with `npm run build:vinext` using production Clerk keys, then `cf deploy --prebuilt --secrets-file <private-json-file>` containing only `DATABASE_URL`, `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY` and `CLERK_WEBHOOK_SIGNING_SECRET`. Keep that file outside the repository and delete it after use. Production uses Neon branch `main`; local development and preview environments use a separate `development` branch with distinct credentials.

For Vercel, import the repository and wire the [Doppler integration](https://docs.doppler.com/docs/vercel); keep previews on their own Neon branch and Clerk development instance. For any other host, inject a scoped Doppler service token through that platform's secret store and run `doppler run -- npm run start`. Never commit a service token, and keep migrations out of routine builds and untrusted pull-request jobs.

---

## Versions and tested behaviour

| Component           | Version                  |
| ------------------- | ------------------------ |
| Next.js             | 16.4.5 (Active LTS line) |
| Node.js             | 26.13.0 LTS              |
| React / React DOM   | 19.3.1 stable            |
| TypeScript compiler | 7.0.2 stable             |

TypeScript 7's native compiler is installed as `@typescript/native` via an npm alias and still exposes `tsc`, so `npm run typecheck` and Next's CLI checker use it. Tools needing the older JavaScript compiler API resolve `typescript` to Microsoft's `@typescript/typescript6` package, per [Microsoft's side-by-side guidance](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/#running-side-by-side-with-typescript-6.0). Next.js 16 builds with Turbopack, `src/proxy.ts` handles Clerk request authentication, and ESLint runs explicitly because Next.js 16 no longer does so during builds.

### Testing

Vitest covers permissions, message bodies, the storage router and R2 signing, the Clerk webhook, the job helper, conversation rendering and an integration suite against a real Postgres. Playwright covers the browser flows with `@axe-core/playwright` accessibility gates. CI installs the lockfile, runs `npm audit --audit-level=low`, type checks, lints, tests and builds against placeholder values — no live Clerk, Neon or R2 calls.

`npm audit` reports zero vulnerabilities, including development dependencies, from a clean `npm ci` of the committed lockfile. Jest was replaced by Vitest because its `deepmerge` 4.3.1 dependency has no patched stable release for [GHSA-gcqx-w48m-w2h4](https://github.com/advisories/GHSA-gcqx-w48m-w2h4). The `overrides` in `package.json` pin patched Minimatch and esbuild versions, and scope three ESLint plugin peer ranges to ESLint 10 — remove those peer overrides once upstream declares support.

---

## Documentation

- [Design documentation](docs/design/README.md) — SDD, UI/UX specification, HLD, LLD, database schema and API interfaces.
- [Implementation and verification notes](docs/IMPLEMENTATION.md) — setup, supported flows, runtime choices and release gates.
- [Public readiness](docs/PUBLIC-READINESS.md) — launch gates and verification evidence.
- [Operations](docs/OPERATIONS.md) — maintenance, backup and recovery procedures.
- [Account lifecycle](docs/ACCOUNT-LIFECYCLE.md) — retained history, administrator succession and deletion behaviour.

`npm run check:deployment` probes the public deployment and `npm run test:load` runs an explicit load smoke against a disposable development database. Neither establishes the full 1,000-client capacity target.

Adapted from [Anh Dao's Next.js guidelines](https://github.com/zitianqin/anh-dao-2024-nextjs-guidelines), built on Nam Dao's original work; the Pages Router, TypeScript, Tailwind, tRPC and Zod architecture is retained.
