# Marketplace platform roadmap

This is a dependency-ordered roadmap. Build a reliable marketplace core first; release each vertical behind feature flags and policy configuration. A feature is not complete because a page exists: the data model, permissions, state transitions, payment/refund logic, admin tools, tests, migration and observability must all exist.

## Phase 0 — Separate white-label foundation

**Purpose:** create a clean, independent repository and remove assumptions that belong only to the Posmana POS website.

Deliverables:
- Create a separate private repository, provisionally named marketplace-platform.
- Copy the EmDash/Astro foundation selectively; do not make a public fork carrying Posmana content.
- Replace brand name, logo, site URL, metadata, color tokens, nav, demo data, email identities and sample content with configurable neutral defaults.
- Establish environment-specific configuration, secrets, preview-only deployment and CI.
- Add root agent guidance and install GoogleChrome Modern Web Guidance.
- Document schema ownership, data migrations, feature flags, threat model and backup/restore.
- Keep a clear boundary between EmDash editorial content and transactional commerce tables.

Exit gate: the new repo builds, previews locally, has zero production domain bindings, and contains no Posmana customer/order data or live secrets.

## Phase 1 — Core marketplace and single-vendor store

**Purpose:** make the smallest complete commerce journey work end to end.

Deliverables:
- Customer identity, sessions, profile, addresses and consent settings.
- Email/password authentication; phone OTP adapter interface with a local test provider and a real SMS provider configuration path.
- Catalog: categories, brands, attributes, products, variations, media, price lists and stock.
- Search, facets, sort, product detail, favorites and comparison.
- Cart, shipping/tax quote interfaces, checkout, payment intents and order lifecycle.
- Email/SMS notification event interface.
- Admin catalog/order/customer operations.
- Import/export API, versioned webhooks and public Storefront API.
- A typed CommerceBackend contract and capability registry; implement the native adapter first so a remote WooCommerce adapter can be added without rewriting storefront flows.
- Initial Persian-first UI, with complete English LTR parity.

Exit gate: a single seller can sell and fulfill a real product in payment sandbox with reliable order, refund and audit states.

## Phase 2 — Multi-vendor marketplace

**Purpose:** turn the store into a marketplace with real seller separation and platform controls.

Deliverables:
- Vendor applications, business/profile verification status, approval and suspension.
- Vendor storefronts, memberships, staff roles and scoped permissions.
- Listing ownership, inventory ownership, shipping profiles and return policy.
- Multi-vendor cart decomposition into seller sub-orders.
- Commission rules, platform fees, seller statements and payout eligibility.
- Reviews, seller ratings, buyer/seller support and dispute workflow.
- Fraud, spam, rate limits, moderation queues and audit events.
- Operator dashboard for vendors, orders, commissions, refunds and exceptions.

Exit gate: cross-vendor access tests pass; commission and payout calculations reconcile to a double-entry ledger.

## Phase 3 — WooCommerce migration, remote headless backend and plugin capability parity

**Purpose:** make the platform both a credible destination for merchants leaving WooCommerce and a headless storefront option for merchants who want to keep WooCommerce on a separate backend domain.

Deliverables:
- Read-only discovery and dry-run importer.
- A tenant-scoped remote WooCommerce connector that supports a storefront domain different from the WordPress/WooCommerce backend domain.
- Secure connection onboarding, capability detection, least-privilege API keys, encrypted secret references, health checks, rotation and disconnect/reconnect.
- Store API for customer-facing catalog/cart/compatible checkout; REST API v3 for server-side privileged synchronization; signed webhooks plus scheduled reconciliation.
- A same-origin BFF by default, with a documented Cart-Token path for any deliberate cross-origin Store API use.
- REST API v3 and webhook ingestion; CSV/export import fallback for the separate migration path.
- Idempotent import of products, variants, attributes, categories, media, customers, orders, coupons and reviews.
- Mapping for the supplied plugins: invoices, user profiles, mobile OTP, custom fields, SEO, anti-spam, login protection, backup/restore and optional Anthropic AI provider.
- Source-ID mapping, checksum, reconciliation report, restart/resume and rollback strategy.
- Data migration guide and merchant-facing cutover checklist.

Exit gate: (1) run a rehearsal on a copy of the WooCommerce store, compare source/target counts and totals, test customer account recovery, and record every unmapped field; and (2) connect a test WooCommerce site on a different domain, browse its catalog from the white-label storefront, maintain a cart, complete a supported sandbox checkout, receive a signed order webhook and reconcile the final order. Do not mutate the source store during import rehearsal.

## Phase 4 — Rich media, merchandising and AI content

**Purpose:** increase product confidence and support high-quality product storytelling.

Deliverables:
- Product media gallery with image, video, 360 spin sequence and GLB/GLTF models.
- Configurable lighting, camera, scale, background, poster and viewer height.
- Lazy-load 3D viewer only when selected or visible; preserve a no-WebGL fallback.
- Optional AR handoff on compatible devices.
- Product image variants and responsive media delivery.
- AI-assisted campaign studio for Persian sales infographics, layered designs and motion-graphic storyboards.
- Landing imagery personalization based on selected locale/theme and consented preferences; coarse region is an optional fallback.
- Image-generation queue, moderation, caching and budget caps.

Exit gate: representative devices load a useful product page without waiting for a model or image-generation job; all generated assets have provenance, approval and fallback.

## Phase 5 — Commerce verticals

Each vertical gets its own domain model, admin surfaces, state machine and test suite.

### 5A. Etsy-like makers and custom goods
- Maker profiles and shop storytelling.
- Made-to-order listings, personalization fields, production lead time and custom order requests.
- Craft/material tags and seller policies.

### 5B. eBay-like resale and auctions
- Used/refurbished condition grades and listing history.
- Offers, bids, reserve price, auction close, anti-sniping policy and settlement.
- Seller protection, buyer dispute and provenance controls.
- No auction should settle from client-side timers; server time and idempotent close jobs are authoritative.

### 5C. Airbnb-like stays and experiences
- Hosts, property/experience listings, amenities, calendars, nightly inventory and blocked dates.
- Availability search, reservation hold, booking confirmation, cancellation/refund policy and fees.
- Guest/host messaging, check-in instructions and verification workflow.
- Calendar synchronization adapter (e.g. iCalendar) before deep channel-manager integrations.

### 5D. DoorDash-like food and local delivery
- Restaurant menus, modifiers, opening hours, preparation time and availability.
- Order acceptance, kitchen status, courier assignment, pickup and delivery state.
- Service zones, delivery fee, estimated time and live status.
- Location tracking must be limited to the active delivery and visible only to authorized parties.

### 5E. Digital goods and games
- Digital catalog, entitlement, license/code delivery and download rights.
- Refund/chargeback revocation policy and download limits.
- Publisher/seller verification and proof of distribution rights.
- Do not host pirated game files or redistribute content without authorization.

Exit gate for each sub-vertical: its own end-to-end payment, fulfillment, cancellation/refund, moderation and reporting tests pass before public enablement.

## Phase 6 — Wallet, cards, gift cards and settlement

**Purpose:** provide coherent payment experiences without unsafe financial custody.

Deliverables:
- Payment provider adapters and tokenized saved payment methods.
- Double-entry ledger for captured funds, fees, refunds, vendor payables, reserves and payouts.
- Store credit, gift cards, promotional balance and redemption limits.
- Vendor payout schedule, KYC/KYB status, payout failure/retry and reconciliation.
- Refund, chargeback, dispute and financial audit exports.
- Optional external crypto-wallet connection as a non-custodial identity/payment option.

Rules:
- Never store PAN/CVV.
- A wallet balance in the application is a ledger liability, not a number trusted from the browser.
- Do not allow arbitrary user-to-user transfers until legal, provider and fraud controls are approved.
- Do not custody crypto keys in application storage.
- Legal, tax, consumer protection, KYC/AML and payment-provider review are release gates, not later polish.

## Phase 7 — Fediverse and community

**Purpose:** allow public marketplace content to travel over open social protocols.

Deliverables:
- ActivityPub actors for platform/public shop identities.
- Public product/story activities for Create, Update, Delete, Follow and Undo where supported.
- Remote identity discovery, inbox/outbox, signing, retry queues and moderation.
- User controls for federation and unpublishing.
- Clear separation between public social content and private commerce.
- Report/block controls, spam handling and remote-server trust policy.

Never federate private addresses, order details, payment records, identity documents, or private buyer/seller messages.

## Phase 8 — Agentic commerce and x402

**Purpose:** expose clean, permissioned commerce data and optional machine-paid services.

Deliverables:
- Public /llms.txt, /llms-full.txt, /index.json, per-product Markdown and JSON-LD.
- Merchant-controlled availability and price freshness.
- Agent-friendly product search and catalog APIs.
- Signed-agent identity support as an optional control.
- x402 adapter for paid APIs, premium data or selected digital endpoints.
- Sandbox/testnet first, then a separately approved production network and facilitator.
- Limits, replay protection, settlement reconciliation and transparent user disclosure.

x402 is not a replacement for normal card/bank checkout or the internal marketplace ledger.

## Phase 9 — Tenant and extension platform

**Purpose:** support many white-label storefronts and configurable partner experiences.

Deliverables:
- Tenant/brand registry, theme tokens, locale defaults and policy configuration.
- Hostname routing, custom domains, tenant quotas and domain verification.
- Plugin/extension contracts, permission scopes, event hooks and version compatibility.
- Isolated user code only if a real product requirement justifies Workers for Platforms and its paid operating model.
- Tenant export, backup, restore, offboarding and data deletion.

Do not deploy arbitrary vendor code in the core marketplace worker. Workers for Platforms is an optional later capability, not a first-release dependency.

## Phase 10 — Scale, reliability and operational maturity

Deliverables:
- Queue-based background tasks and replay/dead-letter handling.
- Durable chat, notifications and operational workflows.
- Security review, penetration tests, rate/abuse testing and incident playbooks.
- Automated backups, restore drills, retention and deletion policies.
- Metrics, traces, logs, status page and cost dashboards.
- Accessibility, RTL/LTR, browser and device regression suites.
- Disaster recovery and data export.

## Release strategy

- Keep verticals behind feature flags and route permissions.
- Use local → preview → limited pilot → general availability.
- Every release has migration notes, rollback instructions and owner.
- No production or domain change without explicit approval.
- Never combine a database schema migration and destructive data rewrite in one unreviewed deployment.


## Cross-cutting experience and agent-readiness work (schedule after Phase 0 foundation)

These workstreams apply across phases and must not delay the first catalog slice:

- **Frontend architecture spike:** evaluate TanStack Start for interactive app routes while retaining Astro/EmDash for editorial publishing until a measured decision is made.
- **Design system:** evaluate Effect UI; create an original RedNote-inspired discovery/social-commerce theme with tenant tokens, RTL/LTR parity and moderation controls.
- **Build tooling:** test Rolldown compatibility and keep a supported bundler fallback. Rust/WASM (.rs) is optional and requires profiling evidence.
- **SEO graph:** aggregate Yoast-imported and native metadata/schema into one deduplicated, validated schema.org graph.
- **Agent discovery:** expose Cloudflare-style public Markdown and index endpoints from authorized TanStack Start server routes.
- **Medicine price transparency:** plan a TrumpRx-like price comparison/savings discovery vertical, gated by verified sources, licensed partners, privacy review and jurisdictional legal approval.
- **Profile update:** “اپدیت مبینا 3030 profile” remains unscoped; clarify the exact profile, owner, source and authorized fields before implementation.

Detailed requirements and acceptance checks: `EXPERIENCE-SEO-AGENTS.md`.
