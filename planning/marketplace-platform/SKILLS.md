# Agent skills and task playbooks

Use skills as focused working modes. Do not load every reference for every task; select only the domain relevant to the change.

## Required external skill

### Google Modern Web Guidance
Repository: https://github.com/GoogleChrome/modern-web-guidance

Install in the new repository with Node.js 22+:

\`\`\`bash
npx modern-web-guidance@latest install
\`\`\`

Use it before implementing new browser interactions, CSS layout, animation, 3D media, accessibility or performance work:

\`\`\`bash
npx modern-web-guidance@latest search "CSS logical properties RTL layout"
npx modern-web-guidance@latest search "accessible dialog focus management"
npx modern-web-guidance@latest search "WebGL progressive enhancement"
npx modern-web-guidance@latest legacy-scan .
\`\`\`

Choose and document a Baseline compatibility target. Prefer widely available features or provide progressive fallbacks. Read the CLI's telemetry notice and disable telemetry with DISABLE_TELEMETRY=1 if appropriate.

## Project-local skill definitions

The target repo should eventually have one folder per maintained skill, using the Agent Skills convention where supported. This SKILLS.md is the index and operating contract.

### marketplace-domain-architect
Use for:
- adding a new marketplace vertical;
- deciding whether an entity belongs to catalog, order, booking, delivery, auction or digital entitlement;
- designing state machines and event ownership.

Must produce: bounded context, entities, state transitions, authorization matrix, failure modes, migration and tests.

### cloudflare-platform-engineer
Use for:
- Workers, D1, R2, KV, Durable Objects, Queues, Workflows, service bindings and tenant routing;
- performance, deployment and cost planning.

Must produce: binding map, migration, local simulation, limits/cost note, observability and rollback plan.

### emdash-astro-content-engineer
Use for:
- EmDash collections, fields, page blocks, editorial workflows and Astro server-rendered pages.

Rule: EmDash editorial content is not the authoritative store for inventory, payments, reservations or accounting.

### rtl-i18n-accessibility-engineer
Use for:
- Persian-first design, locale routing, RTL/LTR, typography, keyboard support, accessible controls and translated validation.

Must test fa-IR RTL and en LTR, including mixed-direction SKU, phone, URL and currency strings.

### woocommerce-migration-engineer
Use for:
- WordPress/WooCommerce discovery, source export, mapping, importer and reconciliation.

Must support HPOS, REST API v3, idempotent imports, stable source IDs, dry-run, resume and explicit unmapped-data reports.

### woocommerce-headless-backend-engineer
Use for:
- connecting a remote WooCommerce store as the live commerce backend for a storefront hosted on a different domain;
- Store API cart-token sessions, REST API v3 server-side operations, webhook processing, CORS/BFF design and capability discovery;
- per-tenant source-of-truth rules, credential isolation, connection health and failure handling.

Must produce: threat model (including SSRF), API/capability matrix, least-privilege secret handling, cross-domain cart/checkout tests, webhook replay tests, reconciliation plan and explicit unsupported-extension list.

### payment-ledger-security-engineer
Use for:
- payment adapters, provider webhooks, commissions, refunds, payout, gift-card balance and x402.

Must produce: threat model, double-entry postings, idempotency/replay handling, reconciliation, failure/refund flow and provider sandbox tests.

### otp-identity-engineer
Use for:
- email/password, phone OTP, account recovery, session lifecycle and SMS adapters.

Must produce: hashed short-lived OTP, attempt/resend controls, account-enumeration protection, abuse limits and provider-specific tests.

### activitypub-federation-engineer
Use for:
- public shop/product federation, ActivityPub actors, inbox/outbox and remote moderation.

Must classify every field as public or private and prove private order/customer data cannot reach federation payloads.

### product-media-3d-engineer
Use for:
- GLB/GLTF and 360-frame media, product gallery, viewer controls, AR handoff, image delivery and model optimization.

Must produce: poster/fallback, lazy load, reduced motion, accessible operation, size budget and mobile performance check.

### ai-media-production-engineer
Use for:
- image generation, product campaign art, Farsi infographics and motion-graphic storyboards.

Must produce: verified source brief, prompt provenance, license check, moderation, human approval, editable layers and output fallback.

### trust-safety-operations-engineer
Use for:
- vendor verification, user reports, spam, listing moderation, disputes, account abuse and fraud controls.

Must produce: abuse case matrix, roles, audit trail, appeals and rate limits.

### test-and-release-engineer
Use for:
- CI, end-to-end test, preview release, migrations, backup and restore, observability.

Must never mark a gate passed without actual test output. Keep preview separate from production.

## Standard task workflow

1. Read the relevant goal and roadmap phase.
2. Identify the owning domain and existing contract.
3. Write acceptance criteria and threat/failure cases.
4. Make the smallest vertical slice.
5. Add migrations, API contracts, authorization tests and telemetry.
6. Run targeted tests, full CI and browser checks.
7. Update docs, roadmap status and handoff.
8. Stop at preview until a human authorizes the next release gate.

## Suggested agent task routing

- Storefront and product pages: emdash-astro-content-engineer + rtl-i18n-accessibility-engineer + product-media-3d-engineer.
- Vendor onboarding and seller dashboard: marketplace-domain-architect + trust-safety-operations-engineer.
- Payments and payout: payment-ledger-security-engineer only, with human financial/legal review.
- WordPress imports: woocommerce-migration-engineer + test-and-release-engineer.
- OTP: otp-identity-engineer + trust-safety-operations-engineer.
- Fediverse: activitypub-federation-engineer + trust-safety-operations-engineer.
- x402: payment-ledger-security-engineer + cloudflare-platform-engineer.
- AI campaign assets: ai-media-production-engineer + product owner/editor approval.


### tanstack-start-application-engineer
Use for:
- interactive buyer/seller/operator routes, server loaders/actions, SSR, session boundaries and Cloudflare deployment;
- deciding which routes belong in TanStack Start versus Astro/EmDash.
Must produce: runtime/version matrix, route ownership map, auth threat model, SSR and Cloudflare adapter tests, performance budget and rollback/fallback plan.

### design-system-and-social-commerce-engineer
Use for:
- Effect UI evaluation, tenant theme tokens, RedNote-inspired discovery/feed patterns, responsive cards, RTL/LTR and accessibility.
Must produce: exact dependency/license audit, design tokens, original component inventory, keyboard/screen-reader/reduced-motion tests, moderation/report UX and no-brand-copy review.

### frontend-build-toolchain-engineer
Use for:
- Rolldown/Vite compatibility, build reproducibility, bundle analysis and optional Rust/WASM modules.
Must produce: pinned version matrix, clean CI builds, SSR smoke tests, benchmark evidence for Rust, supply-chain review and a documented fallback.

### seo-schema-graph-engineer
Use for:
- Yoast metadata ingestion, native SEO, canonical/hreflang, Open Graph and schema.org graph aggregation.
Must produce: field mapping, stable @id strategy, duplicate-node detection, JSON-LD validation, source precedence rules and crawl regression tests.

### agent-markdown-discovery-engineer
Use for:
- Cloudflare-style llms.txt, Markdown routes, index.json and agent-readable public content in TanStack Start.
Must produce: endpoint inventory, authorized server-side serializers, freshness/cache rules, tenant visibility tests, privacy leakage tests and crawler policy.

### medicine-price-transparency-engineer
Use for:
- a TrumpRx-inspired medicine price comparison/savings discovery experience.
Must produce: jurisdiction/legal gate, licensed provider/source verification, price provenance and freshness, eligibility disclosures, privacy threat model and explicit exclusion of diagnosis/prescribing unless separately approved.
