# Proposed architecture

## Design principle

Use one platform identity, tenant, catalog-discovery, seller, trust, payment-orchestration and content foundation. Keep different commerce transactions in their own bounded contexts.

Do not turn every domain object into a CMS entry. EmDash is the editorial/content layer. Money, inventory, reservations, auctions, entitlements and dispatch require typed transactional schemas, constraints, event history and idempotency.

## Proposed application layers

### Experience layer
- Astro storefront with server-rendered, crawlable product and category pages.
- Responsive component system with RTL/LTR as a runtime locale decision.
- EmDash-powered landing pages, editorial pages, campaign pages and reusable page blocks.
- Separate buyer, seller and operator workspaces with role-scoped navigation.
- Public API and feed endpoints for partner apps and agents.

### Domain/API layer
Use TypeScript modules with explicit service boundaries:
- Identity and access.
- Tenant/brand configuration.
- Vendor onboarding and permissions.
- Catalog, variants, pricing and inventory.
- Cart and checkout.
- Orders, refunds, returns and fulfillment.
- Booking and availability.
- Food order and delivery.
- Auction and offer.
- Digital entitlement.
- Payment orchestration and ledger.
- Gift card/store credit.
- Messaging, notifications and moderation.
- ActivityPub federation.
- AI media generation and content enrichment.

A domain service owns its state transitions and authorization checks. The storefront must never calculate an authoritative price, payout or auction result.

### Content layer
EmDash owns:
- pages and landing pages;
- articles and help center;
- brand/campaign content;
- reusable marketing/portfolio page blocks;
- vendor editorial stories where approved.

Commerce domain tables own product prices, stock, seller ownership, bookings, order lines, payment state, settlements and digital entitlements. EmDash pages may reference commerce IDs but do not become the canonical ledger or inventory.

## Cloudflare mapping

| Capability | Initial Cloudflare service | Boundary |
|---|---|---|
| Web/API runtime | Workers + Astro | Stateless request handlers and SSR |
| Transactional data | D1 for initial scale | Typed schema, migrations, tenant-scoped queries |
| Media and exports | R2 | Original uploads, 3D models, 360 frames, generated assets, backups |
| Cache | KV | Derived catalog feeds, public configuration, generated-asset metadata |
| Live rooms/state | Durable Objects | Chat rooms, presence, delivery-session coordination, reservation/auction coordination only where needed |
| Background tasks | Queues / Workflows | Email, indexing, media jobs, import batches, payouts, retries |
| Image delivery | R2 + image transformation; Cloudflare Images only after cost review | Variants, optimization and delivery |
| AI image/text | Workers AI or provider adapter | Async generation, content safety, caching and cost limits |
| Tenant execution | Shared Worker first | Consider Workers for Platforms only for a proven isolation/custom-code requirement |
| Email | Email Service / provider adapter + Email Routing | Transactional send and inbound support routing are separate paths |

D1 can be the first transactional store if workload and concurrency remain appropriate. Before large-scale multi-vendor financial traffic, benchmark it and define a Postgres/managed SQL migration path. Do not assume every workload fits one SQLite database forever.

Cloudflare's Workers for Platforms pricing page currently lists a $25/month paid plan and included usage quotas. Treat this as a future budget item, not a free-tier assumption: https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/reference/pricing/

The linked workers-for-platforms-template is marked no longer maintained. The current internal-sites-template is for protected internal static sites, not a complete public multi-vendor runtime. See TEMPLATE-ADOPTION.md.

## External commerce backends and headless WooCommerce mode

The platform must not require every merchant to migrate away from WordPress. Each tenant can select a commerce backend mode:

- `native`: the platform's own transactional catalog, inventory, cart, checkout and order services are authoritative.
- `remote_woocommerce`: an existing WooCommerce store remains authoritative for the capabilities it supports, while this platform supplies the white-label storefront, tenant experience, discovery, and any marketplace services explicitly assigned to the platform.

The storefront and WooCommerce backend may use completely different domain names, for example `shop.brand.example` and `commerce.merchant-host.example`. Do not assume shared cookies, a shared parent domain, a shared database, or same-origin browser access.

### Connector boundary

Implement a typed `CommerceBackend` adapter contract and a capability registry. The storefront must call the contract, not WooCommerce endpoints directly from page components. The native engine and remote WooCommerce connector are separate adapters. Keep source ownership explicit per tenant and per capability; never dual-write the same product, inventory quantity, order or payment state to both systems.

For a connected WooCommerce tenant:

- Use the WooCommerce Store API (`/wp-json/wc/store/v1`) for supported public catalog, cart, shipping quote and customer-facing checkout operations.
- Use the authenticated WooCommerce REST API v3 (`/wp-json/wc/v3`) from server-side connector code for privileged catalog, customer, order, stock and administrative synchronization.
- WooCommerce REST API consumer keys/secrets must remain in encrypted server-side secret storage. Never place them in browser bundles, HTML, client state, public environment variables or logs.
- Store the remote store URL, connection owner, granted scopes, API version, verified capabilities and secret reference in tenant configuration. Do not store the secret itself in ordinary D1 tenant settings.
- Use a dedicated least-privilege WooCommerce integration user/key. Prefer read-only credentials for catalog-only connections; grant write permissions only for operations the tenant has enabled. Support revocation, rotation and a connection health check.
- Verify HTTPS certificates. Validate and pin approved remote hostnames, reject private/link-local/reserved destinations, and defend connection testing and webhook setup against SSRF and DNS-rebinding.
- Require explicit hostname ownership/connection verification before enabling writes or accepting webhooks. Never let a browser-supplied URL become an unrestricted server-side fetch target.

### Different-domain cart, identity and checkout

Prefer a same-origin storefront backend-for-frontend (BFF) that proxies narrowly scoped WooCommerce requests. This keeps privileged REST credentials server-side and gives the storefront a stable API independent of WordPress hosting details.

Where direct cross-origin Store API access is deliberately used, follow WooCommerce's documented Cart-Token flow: obtain the token from a Store API cart response, send it on later cart/checkout requests, and do not assume WordPress login cookies are available across domains. WooCommerce documents that Cart-Token requests can work cross-origin without cookies and that browser credentials should be omitted in that mode. If cookie-based sessions are chosen instead, explicitly allow only the trusted storefront origin in WordPress and configure CORS/cookie behavior for the actual domain arrangement. Never use wildcard CORS with credentials.

REST API keys do not authenticate Store API customer sessions. Treat buyer identity and WooCommerce API authentication as separate concerns. Use an explicit account-linking/identity bridge (for example verified email or phone OTP plus a backend-issued session) and a documented mapping between platform user IDs and WooCommerce customer IDs. Do not treat possession of an integration key or cart token as proof of account ownership.

Headless checkout is capability-based, not assumed. Check whether the installed WooCommerce version, payment gateway, shipping/tax extensions and checkout customizations support the Store API/headless flow. If a gateway depends on classic theme/shortcode checkout or an unsupported extension, clearly mark that capability unavailable and use an approved hosted checkout/redirect or keep that merchant on its existing checkout until an adapter is validated. Never claim every WooCommerce plugin works headlessly.

### Events, consistency and failure behavior

- Subscribe to signed WooCommerce webhooks for the enabled topics (products, orders, customers, coupons and relevant extension events); verify the signature against the configured secret.
- Persist webhook delivery IDs/payload hashes, deduplicate replays, process asynchronously and make handlers idempotent.
- Use webhooks for fast cache invalidation and synchronization, plus scheduled reconciliation to recover missed or disabled deliveries.
- Keep source IDs and last-seen source versions/timestamps. Show connection health and synchronization lag to tenant operators.
- Treat WooCommerce as authoritative for fields assigned to it. Do not silently overwrite changes made in WordPress from a stale platform cache.
- If the backend is unavailable, serve only explicitly safe cached public content; disable stock-sensitive checkout and mutations rather than guessing availability or reporting a false success.
- Keep an auditable mapping between storefront orders and WooCommerce order IDs. Confirm payment/order state from the backend/provider response and verified webhooks, not from a browser redirect alone.

The connector must expose its supported WooCommerce and extension versions, capabilities and limitations. A remote WooCommerce connection is a live integration, not an import job; its operational monitoring, API quota/rate handling, retry policy and disconnect/reconnect flow are part of the product.

References:
- https://developer.woocommerce.com/docs/apis/store-api/
- https://developer.woocommerce.com/docs/apis/store-api/cart-tokens/
- https://developer.woocommerce.com/docs/apis/rest-api/authentication/
- https://developer.woocommerce.com/docs/best-practices/urls-and-routing/webhooks

## Multi-tenancy model

- Every tenant-owned record includes a tenant ID.
- Every vendor-owned record includes an owner/vendor ID.
- Resolve tenant from verified hostname/configuration, not an untrusted client header.
- Every service query includes the tenant scope.
- Every seller-facing read/write also enforces seller scope.
- Platform operators use explicit elevated permissions and audit events.
- Add automated tests that attempt cross-tenant and cross-vendor reads and writes.

A tenant is a white-label storefront/brand boundary. A vendor is a seller within that tenant. Do not conflate the two.

## Catalog model

Shared discovery fields:
- title, slug, localized descriptions, category, brand/maker, media, tags, availability summary, seller, rating/review summary and searchable attributes.

Specialized listing profiles:
- physical product: variants, SKU, barcode, stock, shipping dimensions, tax class;
- handmade/custom: production lead time, personalization schema, materials and made-to-order rules;
- accommodation/experience: capacity, calendar, blocked dates, rates, policies, location disclosure;
- restaurant item: menu, modifiers, preparation and opening-hour constraints;
- digital/game item: entitlement type, license/codes, supported platform and download rules;
- auction/resale: condition, bid rules, offers, reserve, close time and provenance.

Use discriminated types and separate domain tables rather than a large product table with hundreds of nullable fields.

## Transaction model

### Retail order
Cart → quote → payment authorization/capture → parent order → seller sub-orders → fulfillment/shipping → delivery → return/refund.

### Reservation
Availability query → temporary hold → payment/deposit → confirmed booking → check-in/experience → completion or cancellation/refund.

### Food order
Menu selection → delivery-zone quote → restaurant acceptance → preparation → courier assignment → pickup → delivery → completion.

### Auction
Listing → bids/offers → server-authoritative close → winner confirmation → payment window → fulfillment → dispute/refund.

### Digital entitlement
Purchase → provider verification/capture → entitlement issuance → delivery → redemption/usage → refund/revocation policy.

Shared services: identity, customer notifications, payment adapter, ledger posting, fraud checks, support and audit trail. Distinct states and policies remain separate.

## Money and accounting model

- Store amounts as integer minor units plus ISO currency code.
- Persist provider IDs, idempotency keys and webhook event IDs.
- Use double-entry ledger postings for captures, refunds, fees, commissions, reserves, vendor payables, payouts and gift-card/store-credit liability.
- Do not edit past ledger entries. Correct with reversing and replacement postings.
- Compute all totals server-side from authoritative prices, taxes, shipping and discounts.
- Reconcile provider settlement reports to ledger entries.
- Never trust a browser-supplied wallet balance or payout amount.
- Card payments use provider tokens/hosted fields; no raw PAN/CVV storage.

## Authentication and OTP

The WordPress AryaByte plugin reference supports passwordless phone login, OTP through Iranian SMS providers, WooCommerce login/checkout integration, hashed OTP storage, request limits, brute-force protection and Digits migration. Port the capability through an AuthProvider/SMS adapter; do not port its PHP code into the TypeScript service.

Providers listed by the plugin include Kavenegar, SMS.ir, FarazSMS/IPPanel and MeliPayamak. Each adapter must use secrets server-side, normalize phone numbers to E.164 where appropriate, verify sender/provider responses, enforce resend/attempt cooldowns and avoid revealing whether an account exists.

Reference: https://wordpress.org/plugins/aryabyte-mobile-otp-login/

## 3D and 360 product media

Support two different asset types:
1. Actual 3D model: GLB/GLTF (and USDZ where AR handoff is supported), viewed through a lazy-loaded model viewer.
2. 360-degree photography: an indexed sequence of product images controlled by drag/touch/keyboard input.

Store model files and frame manifests as media assets linked to the product. Include a poster image, alt text, attribution/license, file size, camera preset and optional AR metadata. A missing model must never break the product page.

The provided I90 page is a visual reference only; its assets and implementation have not been independently audited. Do not scrape or reuse its product images/model files without permission.

Shopify's current product-media documentation describes GLB/USDZ and product 3D media, and its theme UX guidance recommends an explicit 3D affordance and a "view in your space" control where appropriate:
- https://help.shopify.com/en/manual/products/product-media/product-media-types
- https://shopify.dev/docs/storefronts/themes/product-merchandising/media/media-ux

## AI-generated landing imagery

Inputs permitted:
- selected locale and visual theme;
- explicit, consented preference cookie (e.g. preferred color palette or seasonal campaign);
- coarse country/region context from the edge request, used only as a default when permitted;
- public page/product category context.

Forbidden:
- exact IP address or precise location persisted for creative targeting;
- sensitive trait inference;
- private order/customer/support data in prompts;
- user-generated prompts executed as trusted system instructions.

Flow:
1. Resolve the visitor's locale and existing consent/preferences.
2. Select a deterministic cached campaign/asset if one exists.
3. On cache miss, enqueue an image job; serve a neutral branded fallback immediately.
4. Generate with the configured provider, check safety and brand rules, store asset in R2, record prompt/model/version/provenance, and cache the result.
5. Expire/review assets according to campaign and rights policy.

Do not block HTML on model generation. Do not call a text-to-image model on every landing request. Give visitors a preference reset and a non-personalized mode.

## Fediverse

ActivityPub is for public social publishing and discovery: public shops, public profiles, product announcements and editorial content. Inbox/outbox delivery uses a retry queue and durable actor/object IDs. Implement signatures, actor verification, block/report and remote-domain controls.

Do not federate checkout, private messages, addresses, identity data, order status or payment metadata.

## x402

Use a separate x402 adapter/gateway for selected paid APIs, agent data products or premium digital endpoints. Start on testnet. Keep payment requirements separate from standard cart checkout. Verify/settle through an approved facilitator and reconcile settlement to a ledger record. Protect against replay, overpayment, payment expiry, duplicate fulfillment and wrong network/asset.

Official Cloudflare protocol references:
- https://developers.cloudflare.com/monetization-gateway/x402/
- https://developers.cloudflare.com/agents/tools/payments/x402/


## Frontend application, design system and build toolchain

See `EXPERIENCE-SEO-AGENTS.md` for the full spike and acceptance criteria.

- Evaluate TanStack Start for interactive buyer/seller/operator application routes; retain Astro + EmDash for editorial and marketing until a measured migration decision is approved.
- Evaluate Effect UI as a component/design-system candidate, subject to exact package identity, license, SSR/runtime compatibility, accessibility and RTL testing.
- Use an original, tenant-configurable RedNote-inspired discovery feed pattern; do not copy proprietary branding/assets/layouts.
- Evaluate Rolldown only after testing the selected Vite/TanStack/Cloudflare version matrix. Keep a known-good fallback.
- Rust/WASM is an optional optimization for profiled bounded workloads, not a second default backend. Commerce authorization, pricing and payment rules remain in the typed domain layer.

## SEO metadata and structured-data aggregation

Create one server-side SEO graph assembler shared by Astro/EmDash, TanStack Start, native commerce and remote WooCommerce adapters. Normalize Yoast metadata when imported or fetched, combine it with authoritative platform entities, deduplicate nodes by stable `@id`, and emit one coherent JSON-LD graph. Validate canonical/hreflang/robots/Open Graph and schema.org Product/Offer/Organization/Article/BreadcrumbList nodes. Never invent reviews, ratings, stock, prices or credentials. Yoast is an interoperable source, not a mandatory runtime dependency for native tenants.

## Agent-readable Markdown surface

Implement Cloudflare-style `/llms.txt`, `/llms-full.txt`, `/index.json`, per-resource Markdown and optional `Accept: text/markdown` negotiation through TanStack Start server routes or shared server handlers. Generate from authorized server read models, not client DOM. Enforce tenant and publication visibility; exclude private profiles, orders, addresses, messages, credentials and unpublished listings. Add deterministic output, cache invalidation, attribution/freshness metadata and automated leakage tests.

## Specialist price-transparency vertical

A TrumpRx-inspired medicine price discovery feature is a separately governed comparison/discovery experience, not a prescription marketplace by default. Display verified source, timestamp, eligibility and geographic availability; route fulfillment to licensed providers. No diagnosis, prescription issuance or therapeutic recommendations. Keep disabled until jurisdictional legal review, provider verification, data quality and privacy gates are passed.

## Profile requirement awaiting clarification

The phrase “اپدیت مبینا 3030 profile” is retained as an unresolved requirement in `EXPERIENCE-SEO-AGENTS.md`. Do not modify a real profile until the exact subject, owner, source, requested fields and authorization are confirmed.
