# Implementation handoff

## Current state

This directory is the planning/bootstrap packet transferred into the separate repository imanbarati/marketplace-platform.

No marketplace implementation has been started yet. The separate destination repository imanbarati/marketplace-platform now exists. Its current visibility is public; confirm whether that is intentional before adding code, secrets, private configuration or merchant data.

## What to preserve from the source project

The source project is an Astro + EmDash + Cloudflare Workers/D1/R2 site and already has:
- a Persian-first visual foundation;
- editable EmDash pages and article content;
- reusable marketing and portfolio block renderers;
- member auth experiments and native EmDash comments;
- Cloudflare preview workflow and local-development documentation.

Reuse architecture and generic components selectively. Do not carry these into the new brand unchanged:
- Posmana names, logo, domains, contact details or brand copy;
- POS-specific products, articles, FAQs, promotions or product claims;
- source preview D1 database IDs, secrets, deployment bindings or custom hostnames;
- any customer/order or other production data.

The destination should start with neutral demo content and environment configuration. A true white-label build must not merely hide the Posmana logo while leaving branded SEO, emails, metadata or demo data in place.

## Repository creation handoff

Repository separation status:
1. The owner created imanbarati/marketplace-platform as a separate repository.
2. This planning directory has been copied into it.
3. The next step is to selectively copy the neutral Astro/EmDash foundation, not blindly mirror the Posmana site.
4. Keep Posmana names, URLs, seed data, screenshots, secrets and deployment IDs out of the new project.
5. Add a root AGENTS.md based on planning/marketplace-platform/AGENTS.md and point it to the other planning documents.
6. Set GitHub Actions secrets only after a separate Cloudflare preview account/resource set has been created.

If using GitHub CLI after the repository is created:

\`\`\`bash
gh repo fork imanbarati/posmana-emdash-preview --clone=false
gh repo view imanbarati/marketplace-platform
\`\`\`

If GitHub creates the fork under a different name, rename it in repository settings or use that actual destination URL in subsequent instructions. The commands above are examples; check the resulting repository name before pushing.

## First implementation sprint

Do not attempt all verticals. First sprint is repository separation and a product catalog vertical slice.

1. Copy the architecture foundation and planning docs into the new private repository.
2. Replace all Posmana brand strings, metadata, nav, logo, emails and sample seed content with neutral configurable brand values.
3. Remove POS-specific sample products/articles/promotions from seed data; add harmless generic demo categories/products with explicit fictional-data labels.
4. Establish one source of truth for tenant brand, locale, theme, domain and feature flags.
5. Confirm D1/R2 resources are new and isolated; do not reuse Posmana preview resource IDs.
6. Set local env and run install, typecheck, seed validation and build.
7. Add a minimal typed catalog schema and read-only public product/category API.
8. Implement product list/detail with variants and standard image gallery.
9. Add actual model/360 media types as schema only; keep viewer behind a feature flag until tested.
10. Add tests for tenant boundary and seller ownership before starting checkout.

## Second sprint

Implement customer and seller identity, vendor onboarding, listings, inventory, cart quote and sandbox payment adapter. Add one seller first, then multi-vendor split orders.

Keep the commerce service behind a typed backend interface from the start. The implementation must eventually support two adapters: native platform commerce and a remote WooCommerce backend. Do not bake WordPress URLs, cookies, REST credentials or Woo-specific response shapes into storefront components.

## WooCommerce backend connection handoff

The headless-backend feature is not the same as the migration importer. It must let a merchant keep an existing WooCommerce store as the live system of record while the white-label storefront is hosted on another domain. Example: storefront `shop.brand.example`; backend `store.backend.example`.

Before implementation, agents must read the remote-backend sections in ARCHITECTURE.md and WOOCOMMERCE-MIGRATION.md. The first connector slice should:

1. Define the tenant-scoped `CommerceBackend` contract and capability registry.
2. Add secure connection setup for a remote HTTPS WooCommerce URL and a least-privilege API key; keep secrets encrypted server-side.
3. Implement read-only product/category discovery through a test WooCommerce Store API/REST API v3 connection.
4. Add connection health, version/capability reporting, hostname validation, timeouts and rate limits.
5. Add signed webhook receipt, deduplication and cache invalidation.
6. Add cart/checkout only after Cart-Token or BFF session behavior, payment gateway compatibility and remote-domain CORS requirements have been tested end to end.

Do not assume all WooCommerce plugins or payment gateways are headless-compatible. Do not store two authoritative copies of the same stock/order state. Test with a disposable WooCommerce instance before connecting any live merchant store.

## Required environment separation

- local: local D1/R2 bindings or isolated dev resources;
- preview: separate Cloudflare Worker, D1 and R2 resources;
- production: not provisioned until explicit approval.

Never reuse the source site's Cloudflare D1 database ID, R2 bucket or secrets. Never deploy from the planning branch to the source preview environment.

## Required external accounts and decisions

Before enabling live services, an owner must supply and approve:
- Cloudflare account and the resources/budget for preview;
- transactional email sender/domain and provider configuration;
- SMS provider account and sender line for OTP;
- payment provider(s) and supported countries/currencies;
- legal entity and marketplace payout/settlement model;
- domain and tenant subdomain strategy;
- AI image provider/model and spend cap;
- ActivityPub federation policy and moderation contact;
- x402 network, facilitator and wallet destination only if that feature is approved.

Do not commit these credentials.

## Definition of handoff complete

A new agent should be able to read this pack, clone the new repository, run it locally, understand which features are phase 1 versus future phases, know which secrets are missing, and implement the first catalog slice without touching Posmana production.
