# Changelog

## Unreleased

- Update Workers types, Vite, oxfmt and oxlint. Pin Wrangler to 4.172.1 so the Worker still bundles on Node 22.13. Thanks @dependabot (#26).

- Refresh mature Wrangler, Workers types, Vite, and formatting/lint dependencies while retaining Node 22.13, the two-day cooldown, and the patched ws override. Thanks @dependabot.

- Refresh the mature Worker development tools and patch Miniflare's ws dependency to prevent unbounded automatic pong responses, retaining Node 22.13 and the two-day dependency cooldown. Thanks @dependabot.
- Refresh Wrangler, Workers types, Vitest and formatting/lint tools; enforce the existing two-day dependency maturity policy in pnpm and Dependabot while retaining Node 22.13. Thanks @dependabot. (#22)

- Refresh mature Wrangler, Workers types, Vite/Vitest, and formatting/lint dependencies while retaining Node 22.13 and credential-free bundle validation. Thanks @dependabot. (#21)

- Refresh Wrangler, Workers types, and formatting/lint tooling after the dependency release-age gate, retaining Node 22.13 support and credential-free bundle validation.

- Refresh Vite, Vitest, Wrangler, and Workers types with their latest reviewed patch updates; retain Node 22.13 support and the dependency release-age policy.

## 0.4.0 — 2026-10-16

**Highlights:** Daily essays now use Grok 4.7 with low reasoning effort and a fresh cache namespace.

- Upgrade daily essays to xAI Grok 4.7 with low reasoning effort and a fresh cache namespace for normal and streaming requests.
- Allow 60 seconds for Grok's reasoning and response delivery so slower generations do not become cached fallback pages.

## 0.3.0 — 2026-10-16

**Highlights:** Daily essays now use Grok 4.20 with a fresh cache namespace; dependency updates fix sharp and undici security vulnerabilities.

- Pin daily essay generation to xAI `grok-4.20-0309-non-reasoning` and refresh the cache namespace so the new model produces a distinct daily record.
- Refresh development dependencies, remove the obsolete sharp override now that Miniflare pins the patched version, and schedule grouped weekly Dependabot patch/minor updates.
- Update Wrangler's pinned Miniflare dependencies to fix vulnerable sharp and undici versions that blocked Dependabot security updates; refresh development tooling and check dependencies and Node 22.13 compatibility in credential-free CI.
- Refresh Wrangler, Workers types, formatting/lint tooling, and pnpm while retaining the Node 22.13 minimum.

## 0.2.0 — 2026-07-02

### Highlights

- Generate one canonical daily page per host by coalescing concurrent `/daily` and `/stream` misses inside the Durable Object. Thanks @vincent-peng for [PR #4](https://github.com/steipete/lore.md/pull/4).
- Support authenticated Cloudflare AI Gateway credentials and route the public xAI model identifier correctly through `/compat`.
- Keep streaming clients, stored records, and later daily responses consistent across disconnects, malformed upstream streams, timeouts, and fallback generation.
- Bound Durable Object storage to one active daily slot per cache version, migrate same-day legacy records safely, and refresh the cache namespace after credential repair.
