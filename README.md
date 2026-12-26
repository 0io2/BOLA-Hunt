# BOLA Hunt

BOLA Hunt is an authorized-testing observability console for finding BOLA/IDOR signals in captured API traffic. It imports HAR or JSON OpenAPI files, maps endpoints, accepts two masked test sessions, and produces evidence-backed local findings with JSON/HTML exports.

## Important safety boundary

This MVP is intentionally **local-only**. It parses files in the browser and runs deterministic heuristics; it does not replay requests or send traffic to external systems. Use it only on applications you own or have explicit written permission to test. Any future network replay must add target allowlisting, rate limits, audit logging, explicit confirmation, and secret-safe storage.

## What is included

The dashboard includes an overview, campaign builder, findings explorer, Arabic/English toggle with RTL support, HAR/OpenAPI import, masked Session A/B fields, authorized-scope confirmation, local endpoint analysis, severity/confidence labels, review states, and redacted JSON/HTML report exports.

## Local development

```bash
pnpm install
pnpm dev
```

Open `http://localhost:3000`. The managed Webdev starter uses React, Vite, Tailwind CSS, Express, tRPC, and Drizzle. The current MVP keeps scan state in the browser and does not require database writes for its core flow.

## Verification

```bash
pnpm check
pnpm test
pnpm build
```

## Project layout

- `client/src/pages/Home.tsx` — dashboard, campaign builder, findings explorer.
- `client/src/lib/analyzer.ts` — local HAR/OpenAPI parsing, deterministic analysis, redaction.
- `client/src/lib/analyzer.test.ts` — behavior tests for parser, findings, and redaction.
- `requirements.md` — product requirements and safety constraints.
- `architecture.md` — design and technical architecture.
- `public/manus-routes.json` — stable application routes.

## Roadmap

A production network-enabled edition should be implemented as a separate milestone with an explicit authorization workflow, strict domain allowlists, no raw credential persistence, per-request throttling, tamper-evident audit logs, and a review gate before any replay occurs.
