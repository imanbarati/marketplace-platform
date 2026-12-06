# WooCommerce integration, headless backend and migration

## Objective

Support WooCommerce in two distinct ways: as a source from which a merchant can migrate into the platform's native commerce engine, and as a live remote/headless commerce backend that can remain on a separate domain from the white-label storefront.

These are separate operating modes. A merchant must not be forced to migrate before using the new storefront. In connected-backend mode, WooCommerce remains the source of truth for the capabilities assigned to it; in migration mode, imported records become native platform data after a controlled cutover. Implement compatible behavior and adapters—not copied proprietary PHP source, plugin assets, or license-restricted code.

## Two supported operating modes

| Mode | System of record | Storefront | Main use |
|---|---|---|---|
| Native platform | Platform transactional services | Platform storefront | Merchant migrates off WooCommerce or starts fresh |
| Connected WooCommerce backend | Existing remote WooCommerce store for enabled capabilities | Platform storefront on an independently configured domain | Merchant wants the new design/marketplace UX without replacing WordPress/WooCommerce yet |

In connected-backend mode, a tenant may run its public storefront at `https://shop.brand.example` while WooCommerce remains at `https://store.backend.example` or another unrelated domain. They do not need to share a domain, WordPress install, database or hosting provider.

### Remote connection setup

- Require an HTTPS WooCommerce base URL and a deliberate owner-authorized connection flow.
- Verify the hostname and store API reachability before saving the connection. Reject localhost, private, link-local and reserved IP destinations; re-check DNS resolution to reduce SSRF and DNS-rebinding risks.
- Create a dedicated WooCommerce integration user and API key with the minimum permissions required. Keep consumer key/secret encrypted server-side; never expose them to the browser or write them to logs.
- Store only a secret reference plus non-secret connection metadata in tenant configuration: backend URL, connection status, WooCommerce/WordPress versions, granted permissions, enabled capabilities and last health check.
- Support read-only catalog connections as a distinct permission profile; require read/write access only when the platform must create/update orders, customers, inventory or other remote records.
- Provide test connection, capability discovery, credential rotation/revocation, disconnect, reconnect and operator-visible health status.
- Treat each tenant's remote connection and secrets as isolated. Do not let tenant admins choose arbitrary server-side fetch URLs for later requests without validation.

### API responsibilities

| Use case | Preferred interface | Notes |
|---|---|---|
| Public products, categories, cart and supported checkout operations | WooCommerce Store API | Customer-facing API; does not expose arbitrary private store/customer data |
| Privileged products, customers, orders, coupons and stock synchronization | WooCommerce REST API v3 | Server-to-server only; consumer key/secret remain secret |
| Change notification | WooCommerce webhooks | Verify signatures, deduplicate deliveries, enqueue processing and reconcile missed events |
| WordPress-specific profile or extension behavior | Narrow, versioned custom adapter only when needed | Never assume a plugin's PHP admin/UI behavior is automatically exposed over REST |

Do not use the REST API consumer key/secret to authenticate Store API cart or customer requests. Do not send privileged REST API credentials from the browser. Do not build new integrations on legacy WooCommerce API versions or direct SQL against WordPress/WooCommerce tables.

### Different-domain cart, customer and checkout behavior

The default design should be a same-origin BFF under the storefront domain. The BFF securely calls the remote WooCommerce APIs and exposes a narrow tenant-scoped API to the storefront. This avoids making browser components depend on WordPress CORS configuration and keeps privileged keys on the server.

For a deliberately direct cross-origin Store API flow, use WooCommerce's documented `Cart-Token` header for cart continuity. A cart token can be sent on subsequent Store API cart and checkout requests without relying on cookies; WooCommerce documents using omitted browser credentials for that cross-origin token flow. If using cookie-based sessions, explicitly allow only the trusted storefront origin in WordPress and configure the required CORS and cookie behavior. Never use wildcard origins with credentialed requests.

Customer sign-in is a separate integration from the server's WooCommerce API key. Choose and document one account strategy per tenant:
- platform identity with verified account linking to a WooCommerce customer ID;
- a supported SSO/identity bridge;
- or WooCommerce-hosted/redirected account flows where plugin compatibility requires it.

Phone OTP may be supplied by the platform or a compatible WordPress plugin, but account linking must verify control of the matching email/phone and prevent duplicate or cross-tenant account merges. Cart tokens are not login tokens and do not authorize order-history access beyond the Store API's documented customer session behavior.

Before enabling headless checkout, test the exact WooCommerce version, payment gateway, shipping/tax extensions, checkout fields and custom plugins. A gateway that only supports classic theme/shortcode checkout is not automatically headless-compatible. Mark unsupported capabilities explicitly and provide a tested hosted-checkout/redirect fallback where available; otherwise keep checkout on the existing WooCommerce domain until the connector is ready.

### Synchronization and source-of-truth rules

- Define a per-tenant capability ownership map. In connected mode, WooCommerce owns the assigned product, variation, stock, coupon, customer/order and tax/shipping records; the platform owns its brand, presentation, editorial content and tenant configuration.
- Never dual-write the same entity to the platform-native database and WooCommerce. Use stable source IDs and an explicit adapter boundary.
- Use webhooks for near-real-time invalidation and updates, with signature verification, idempotency, async processing and retry handling.
- Run periodic reconciliation to detect missed webhooks, stale caches, deleted records and mapping drift.
- Cache public catalog data with bounded TTLs, but never let stale inventory/price data silently authorize checkout. Revalidate price, stock, shipping and tax through the backend during the authoritative quote/checkout flow.
- Make order creation and mutation idempotent. Persist the platform order reference and remote WooCommerce order ID and reconcile final status from backend responses and verified events.
- When the remote store is unavailable, show safe cached public content only; disable checkout or mutations that require fresh backend state. Do not report payment success because the browser reached a return URL.
- On disconnect, preserve the mapping/audit history, stop new writes, provide export/reconnect guidance and make the transition to native mode an explicit migration project—not an automatic switch.

## WooCommerce core parity

| WooCommerce capability | New platform module | Acceptance notes |
|---|---|---|
| Products and simple products | Catalog | Stable source ID, slug, status, tax class, descriptions and media |
| Variable products and attributes | Variants | Parent/variant relation, option values, SKU, price, stock |
| Categories, tags and brands | Taxonomy/catalog facets | Preserve hierarchy and translated labels |
| Inventory | Inventory ledger | Source stock import, reservations and adjustments are auditable |
| Cart and checkout | Cart/checkout service | Server-authoritative totals, shipping, tax and discount quote |
| Orders and line items | Order domain | Preserve source IDs, currency, totals, status and timestamps |
| Customers and addresses | Identity/customer profile | Match carefully; do not merge on name alone |
| Coupons | Promotion engine | Usage limits, validity, product/category restrictions |
| Reviews | Reviews/trust | Preserve rating/body/author/date and moderation state |
| Shipping zones/methods | Fulfillment rules | Import as draft policy and require review |
| Taxes | Tax configuration | Preserve source setup, but require regional legal review |
| Refunds | Refund workflow/ledger | Reconcile each refund against provider and original order |
| Webhooks and REST integrations | Public API/event gateway | Versioned contracts, signature verification, idempotency |

Use the WooCommerce REST API v3 and Store API as appropriate. Do not build a new integration on the removed legacy REST API. WooCommerce documents the REST API for managing products, orders, customers, coupons and related resources; Store API is the unauthenticated customer-facing cart/checkout/product surface and deliberately excludes sensitive customer data.

References:
- https://developer.woocommerce.com/docs/apis/
- https://developer.woocommerce.com/docs/apis/rest-api/
- https://woocommerce.com/document/webhooks/

### HPOS compatibility

WooCommerce High-Performance Order Storage means order records may live in dedicated order tables rather than the historical posts/postmeta tables. Do not write SQL that assumes all orders are WordPress posts. Use WooCommerce APIs/CRUD or the REST API for export and import. The source store's own configuration determines how legacy compatibility data is synchronized.

Reference: https://developer.woocommerce.com/docs/features/orders/high-performance-order-storage/

## Supplied plugin list: capability map

| Existing plugin | Capability to port | Proposed destination |
|---|---|---|
| WooCommerce | Store, catalog, cart, checkout, orders, coupons, taxes, shipping | Commerce core |
| Pepro Invoice / فاکتورساز حرفه‌ای پپرو | PDF/HTML invoice, email attachment, shipping label, tracking code, stock/report exports, one-page checkout workflows | Invoice and fulfillment documents |
| Pepro Profile Builder / پروفایل‌ساز پپرو | Account pages, profile editing, login/register forms, user dashboard and WooCommerce account integration | Identity and account workspace |
| AryaByte Mobile OTP Login / ورود و عضویت پیامکی آریابایت | Phone OTP, SMS gateways, checkout login, OTP security limits, Digits migration | Authentication/SMS adapter |
| Advanced Custom Fields | Structured custom fields, field groups and repeaters | Schema/extension metadata and EmDash editorial fields |
| Yoast SEO | Titles, descriptions, canonical URLs, sitemaps, structured data and editorial analysis | SEO service and content editor integration |
| Wordfence | WAF-like controls, malware/security alerts, login protection and audit views | Platform security operations; Cloudflare controls plus app-level defenses |
| Limit Login Attempts Reloaded | Login rate limits, lockout and abuse telemetry | Identity rate limiting and risk controls |
| Akismet | Spam classification for comments/forms/listings | Moderation/anti-spam provider adapter |
| UpdraftPlus | Scheduled backup, restore, local and remote storage targets | Platform backup/restore service |
| WordPress AI Provider for Anthropic | Optional Anthropic provider for content/editorial AI assistance | Provider-neutral AI gateway |

### AryaByte OTP notes

The WordPress.org listing describes passwordless phone login, SMS OTP, WooCommerce login/checkout integration, hashed OTP storage, request throttling, brute-force protection and Digits migration. It lists Kavenegar, SMS.ir, FarazSMS/IPPanel and MeliPayamak as supported provider choices.

Port an equivalent user flow and provider adapter interface. Store OTPs hashed with expiry, bind an OTP to a normalized destination and purpose, enforce per-number and per-IP rate limits, and never log secrets or raw OTPs. Use an account-neutral response to avoid user enumeration.

Source: https://wordpress.org/plugins/aryabyte-mobile-otp-login/

### Invoice and profile behavior

- Invoice numbering must be tenant-configurable and collision-safe.
- Generated invoices must snapshot the legal seller/billing details used at purchase time.
- Reissuing a document must create a version/audit record rather than silently overwrite the original.
- User profiles must keep public shop information separate from private customer identity/address information.
- PDF/email delivery must use an authenticated transactional email provider; never expose invoice URLs without authorization or expiry.

### SEO and structured data

- Generate localized canonical URLs and hreflang relationships.
- Product/Offer schema must match visible stock/price/currency/availability.
- Review schema must reflect actual published reviews and must not invent ratings.
- Create dynamic XML sitemaps and robots controls by tenant and locale.
- Provide public Markdown and agent discovery endpoints, but do not expose private or unpublished inventory.
- AI enrichment must preserve the source specs; human-review all technical product claims.

### Security, spam and backup

Wordfence, Limit Login Attempts and Akismet should become platform-level services rather than one-to-one clones. The protection layer should include rate limiting, bot controls, account risk events, listing moderation, abuse reports, audit logs, dependency scanning and backup monitoring.

UpdraftPlus's remote backup destinations are a portability checklist, not a mandate to implement every provider in release one. Start with R2 and a documented export format; later add S3-compatible storage, SFTP/WebDAV or user-authorized cloud drives through adapters.

## Migration method

### Step 1 — Discover
- Record WordPress, WooCommerce and plugin versions.
- Record whether HPOS is enabled.
- Inventory currencies, tax classes, shipping zones, payment gateways, statuses, webhooks, custom fields and all active/inactive plugins.
- Identify existing customer authentication sources (WordPress passwords, Digits, AryaByte phone metadata).
- Export a source manifest with counts and a schema fingerprint.

### Step 2 — Dry-run export
- Use WooCommerce REST API v3 and WordPress REST endpoints for supported data.
- Export media references and download originals only with permission.
- Read plugin-specific metadata where documented.
- Never scrape admin HTML or write directly into WordPress production tables.
- Store source IDs and mapping records in the import manifest.

### Step 3 — Normalize
- Normalize currency, phone number, locale, date and address formats.
- Map product variations and attributes to the new catalog model.
- Map order status carefully; retain source status and timestamp.
- Preserve historical totals rather than recalculating past invoices with current tax rules.
- Detect duplicate SKUs, emails, phone numbers and conflicting IDs and report them for review.

### Step 4 — Import in dependency order
1. Tenant and locale configuration.
2. Categories, attributes and catalog schema.
3. Brands, vendors and vendor ownership mapping.
4. Products, variants and media.
5. Customers and address records.
6. Coupons, reviews and SEO metadata.
7. Orders, line items, refunds and invoice snapshots.
8. Plugin metadata and per-user settings.
9. Reconciliation and post-import validation.

### Step 5 — Validate and rehearse
- Compare counts and totals by record type, currency and status.
- Reconcile order totals, refunds, coupons, tax, shipping and vendor payable.
- Sample-check product images, variations, stock and URLs.
- Check every source order has one target mapping.
- Re-run the import to prove idempotency.
- Test backup/restore of the imported data.
- Record unmapped data in a CSV/JSON report; never silently discard it.

### Step 6 — Cutover
- Perform a final delta export after a planned read-only window.
- Verify payment provider webhooks and notification endpoints.
- Keep the WordPress source read-only and available for rollback until the new platform is accepted.
- Switch traffic only after explicit approval and a documented rollback plan.
- Never change Posmana DNS or production routing during development.

## Password and identity migration

Do not assume WordPress password hashes can be used by the new authentication provider. Prefer:
- phone OTP re-verification for users with verified phone metadata;
- password reset for users whose hash cannot be safely and officially verified;
- verified email ownership before merging duplicates;
- a source account ID mapping retained for audit.

Do not export API keys, session cookies, password reset tokens or OTP secrets.

## Import tooling requirements

The importer must support:
- dry-run mode;
- batch and cursor pagination;
- checkpoint/resume;
- idempotency keys;
- per-record error output;
- retry/backoff for transient errors;
- rate limiting;
- mapping table and source IDs;
- checksums for downloaded media;
- reconciliation reports;
- rollback or compensating deletion for test imports.
