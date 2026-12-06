# White-label marketplace platform — planning pack

This directory defines the product and engineering plan for a separate, white-label, RTL-first multilingual commerce platform. It is a planning handoff, not a production implementation.

## Proposed destination

- Proposed new repository: imanbarati/marketplace-platform
- Working branch containing this plan: white-label-marketplace-plan
- Source reference: imanbarati/posmana-emdash-preview
- Brand: neutral / configurable. Do not ship Posmana names, logos, production URLs, sample POS products, or existing customer data as the new platform's brand or demo data.

The destination repository, imanbarati/marketplace-platform, has now been created. This planning pack is being transferred here from the source planning branch. The destination repository is currently public; review its visibility and remove any sensitive material before adding implementation code or secrets.

## Read in this order

1. GOALS.md — product boundaries and measurable acceptance criteria.
2. ROADMAP.md — phases, dependencies and release gates.
3. ARCHITECTURE.md — proposed Cloudflare/Astro/EmDash service boundaries.
4. WOOCOMMERCE-MIGRATION.md — remote/headless WooCommerce backend connection, migration/import, and supplied WordPress plugin capability plan.
5. TEMPLATE-ADOPTION.md — how to adopt each Cloudflare/Google reference without copying obsolete assumptions.
6. AGENTS.md — execution rules for coding agents.
7. SKILLS.md — recommended agent skills and task playbooks.
8. HANDOFF.md — repo setup and the first implementation sequence.

## Product summary

Build a modular marketplace platform that can serve as:
- a general multi-vendor store;
- an Etsy-like maker and handmade marketplace;
- an Airbnb-like accommodation and experience booking marketplace;
- a DoorDash-like food ordering and local delivery marketplace;
- an eBay-like second-hand, offers and auction marketplace;
- a digital and game goods marketplace;
- a gift-card, store-credit, wallet and tokenized-card experience;
- an agent-readable commerce catalog and optional x402-paid API/content surface;
- a federated public presence using ActivityPub-compatible publishing.

These are product domains, not one universal transaction type. Share identity, merchant accounts, catalog discovery, trust, payments orchestration, notifications and administration; keep orders, reservations, deliveries, auctions and digital entitlements as distinct domain workflows. The storefront must support both the platform's native commerce engine and an existing WooCommerce installation connected as a remote/headless backend on a different domain.

## Hard boundaries

- RTL-first is not RTL-only. Persian is the first-class design and content locale; English and other LTR locales must be first-class too.
- Keep the new platform white-label and configuration-driven.
- Do not use EmDash content entries as the transactional database for money, stock, orders, bookings or ledger events.
- Do not store raw payment-card numbers or CVV. Use tokenized payment-provider integrations.
- Do not build a custodial crypto wallet in the MVP.
- Do not infer sensitive user traits or store precise visitor IP location for landing-page personalization.
- Do not generate uncached AI imagery synchronously on every page request.
- WooCommerce is both a migration source and a supported external headless backend. A tenant may keep WooCommerce as its system of record while the white-label storefront runs on a separate domain; see WOOCOMMERCE-MIGRATION.md.
- Do not promise full compatibility with every third-party WooCommerce extension. Port the capabilities in WOOCOMMERCE-MIGRATION.md and provide versioned import/export and backend-connector adapters.
- No production deployment, custom-domain change or DNS change without explicit approval.


## Additional cross-cutting plans

Read `EXPERIENCE-SEO-AGENTS.md` for:
- TanStack Start interactive app evaluation alongside Astro + EmDash editorial;
- Effect UI evaluation, original RedNote-inspired social-commerce theme and RTL/LTR design tokens;
- Rolldown compatibility and optional benchmark-driven Rust/WASM;
- TrumpRx-inspired medicine price transparency with legal/provider/privacy release gates;
- Yoast + native schema.org graph aggregation;
- Cloudflare-style Markdown/agent discovery endpoints for TanStack Start;
- unresolved “اپدیت مبینا 3030 profile” requirement, which must be clarified before action.
