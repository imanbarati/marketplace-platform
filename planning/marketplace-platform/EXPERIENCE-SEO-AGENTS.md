# Experience, frontend toolchain, pricing discovery, SEO graph and agent interface

This document adds cross-cutting product and engineering requirements. It does not change the existing hard boundaries: white-label, Persian-first RTL with full LTR parity, separate transaction domains, preview-first delivery, and no production changes without approval.

## 1. Frontend direction: TanStack Start with a deliberate Astro/EmDash boundary

Evaluate **TanStack Start** as the primary interactive application framework for the marketplace experience, especially buyer, seller and operator workspaces. Do not automatically replace Astro/EmDash.

Proposed split:
- Astro + EmDash: editorial publishing, marketing pages, long-form content and existing content authoring workflows where it remains the best fit.
- TanStack Start: interactive application routes, authenticated dashboards, complex forms, social feed interactions, seller tools and commerce flows.
- Shared packages: design tokens, accessible UI primitives, typed API clients, locale/i18n utilities, schema types and domain contracts.
- Cloudflare Workers: deployment/runtime target only after adapter compatibility, SSR, streaming, caching, D1/R2 bindings and preview workflows are proven in CI.

Before committing, build a small spike that tests SSR, route loaders/actions, server functions, authentication/session handling, error boundaries, streaming, asset handling, Cloudflare deployment adapter, local development and observability. Document the version matrix and migration/rollback path. Avoid maintaining two competing implementations of the same route.

## 2. Effect UI design system and RedNote-inspired social-commerce experience

Adopt **Effect UI** as a candidate design-system/component foundation after a compatibility and accessibility spike. Treat it as a component and interaction reference, not a reason to surrender the platform's own brand identity. Confirm the exact package/repository and licensing before adding dependencies; do not assume similarly named Effect libraries are interchangeable.

Create a neutral, white-label theme inspired by the *interaction patterns* of RedNote / Xiaohongshu:
- discovery-first home feed with image/video cards, creator attribution, collections and topic channels;
- editorial product storytelling, shoppable posts and maker/shop profiles;
- save/collect, follow, comment, report and share interactions;
- clear distinction between sponsored placements, organic posts and merchant listings;
- Persian RTL and English LTR parity, keyboard navigation, screen-reader labels, reduced-motion support and accessible contrast.

Do not copy RedNote logos, proprietary assets, exact screen layouts or brand identifiers. Build a configurable theme-token system (color, type, spacing, radius, elevation, density, motion and card variants) so tenants can choose editorial, marketplace, social or minimal storefront modes. The current proposed warm-paper/teal palette is only a neutral starter theme, not a hard-coded brand.

## 3. Effect / Rust (.rs) boundary and Rolldown build tooling

Evaluate **Rolldown** as the bundler in the Vite-compatible frontend toolchain where supported by the selected TanStack Start and Cloudflare adapter versions. Pin versions and run clean install, dev, production build, SSR smoke test, source-map and bundle-size checks before adoption. Keep a documented fallback to the supported stable bundler if a plugin or adapter is incompatible.

For Rust (.rs), use it only where profiling proves a meaningful benefit or a native/WASM library materially improves a bounded workload (for example, CPU-heavy media processing, search indexing or a portable parser). Keep core commerce rules, authorization, pricing and payment orchestration in the typed server domain layer initially. Any Rust/WASM module needs a narrow typed interface, reproducible build, supply-chain/license review, fuzz/property tests where appropriate, and a JavaScript fallback. Do not introduce Rust as a parallel application backend merely for novelty.

If “Effect” refers to the TypeScript Effect library rather than Effect UI, evaluate it separately for typed errors, retries, resource safety and background workflows; do not conflate the two projects.

## 4. Transparent medicine-price discovery (TrumpRx-like reference)

Add a **medicine price transparency and savings discovery** capability as a separately governed vertical, not a general prescription marketplace by default.

Potential capabilities:
- searchable medicine information using verified generic/brand identifiers and normalized package/strength/form fields;
- compare publicly available cash prices, discount-program prices and participating pharmacy offers with source, location, timestamp and eligibility terms;
- explain that advertised savings, insurance coverage, coupons and final checkout prices can differ;
- route users to a licensed pharmacy/provider or official program for fulfillment; no prescription issuance or diagnosis;
- source provenance, update cadence, stale-price warnings, correction/report workflow and geographic availability;
- privacy-minimizing search; do not sell or use sensitive health searches for ad targeting.

Release gates: jurisdiction-by-jurisdiction legal/regulatory review, pharmacy/provider verification, medicine-data quality review, privacy/security assessment and clear disclaimers. No prescription fulfillment, medical recommendation, therapeutic substitution or clinical decision support unless separately approved and staffed by qualified regulated partners. Keep this vertical disabled until those gates pass.

## 5. Yoast-compatible SEO and schema.org graph aggregation

Build one **canonical SEO metadata and structured-data aggregation service** across native content, native commerce and remote WooCommerce sources.

Requirements:
- ingest/map Yoast SEO fields from WordPress/WooCommerce where present (title, meta description, canonical, robots, Open Graph/social metadata and supported schema settings);
- combine with native tenant, product, offer, seller, review, article, breadcrumb and organization data;
- emit a single validated JSON-LD graph per page using stable @id values and explicit entity relationships;
- support schema.org types only when the page content genuinely qualifies (for example Organization, WebSite, WebPage, BreadcrumbList, Product, Offer, AggregateRating, Article, Person or LocalBusiness);
- deduplicate overlapping Yoast and platform nodes, preserve source ownership and avoid contradictory prices, availability, ratings or canonical URLs;
- never fabricate reviews, ratings, stock, price, medical claims or business credentials;
- render locale-correct canonical/hreflang, robots directives, Open Graph and Twitter metadata;
- allow tenant-level templates and safe overrides while retaining validation and preview tools;
- provide schema snapshots, structured-data tests and regression tests for duplicate/missing @id, invalid currency, stale Offer data and accidental noindex/canonical conflicts.

Yoast is an input/compatibility source, not a dependency for native SEO. Do not inject a second independent JSON-LD graph if Yoast already emitted equivalent entities; normalize/merge at the server-rendered document boundary.

## 6. Cloudflare-style Markdown and agent discovery for TanStack Start

Provide a predictable agent-readable surface inspired by Cloudflare's agent-visibility/Markdown conventions, adapted to TanStack Start routes and the platform's permission model.

Public endpoints to plan:
- `/llms.txt`: concise site map and guidance for agents;
- `/llms-full.txt`: fuller public documentation/catalog guide;
- `/index.json`: machine-readable index of public pages and catalog records;
- `/products/{slug}.md`, `/categories/{slug}.md`, and selected public editorial `.md` routes;
- content negotiation for Markdown (for example, `Accept: text/markdown`) where it does not break normal HTML routes;
- JSON-LD and canonical HTML remain available for search engines and ordinary browsers.

Implementation rules:
- derive Markdown from the same authorized server-side route loaders/domain read models as HTML; never scrape rendered client DOM;
- include canonical URL, title, locale, last-updated timestamp, source attribution and availability/price freshness metadata where applicable;
- expose only public and explicitly publishable fields; exclude customer profiles, private seller data, carts, orders, addresses, messages, credentials, internal IDs and unpublished listings;
- enforce tenant visibility, product publication state, rate limits, cache policy and robots/agent policy consistently;
- avoid leaking unlisted or access-controlled records through indexes, search, sitemaps or Markdown variants;
- make output deterministic, versioned and cacheable; invalidate on publish/update/unpublish;
- add tests proving that private data never appears in Markdown, JSON indexes, feeds or schema graphs.

For TanStack Start, implement these as server routes/handlers with shared content serializers and route metadata, not client-only components. Document crawler behavior and a human-readable agent policy. Agent endpoints are discovery interfaces, not authorization bypasses or an alternative checkout path.

## 7. Profile update — unresolved owner/reference

A requested item was phrased as “اپدیت مبینا 3030 profile”. Keep this as an unresolved product-owner task. Do not invent a person, account, profile URL, data source or profile fields. Before implementation, confirm whether this means a user/creator profile, merchant profile, tenant demo profile, or a specific external profile named “Mobina 3030”; then define the authorized source, fields, visibility and update action.

## Acceptance checklist

- [ ] TanStack Start architecture spike passes on the intended Cloudflare runtime.
- [ ] Effect UI candidate is identified, license-checked and keyboard/RTL audited.
- [ ] Rolldown compatibility is proven; fallback is documented.
- [ ] Rust is introduced only for a benchmarked bounded workload with fallback.
- [ ] RedNote-inspired feed is original, tenant-themed and moderation-ready.
- [ ] Medicine-price discovery has legal, privacy and verified-source gates before enablement.
- [ ] Yoast/native schema aggregation emits one coherent, validated graph.
- [ ] Markdown/agent endpoints are generated server-side and pass public/private leakage tests.
- [ ] “Mobina 3030 profile” requirement is clarified before any profile mutation.
