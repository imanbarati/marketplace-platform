# Product goals and acceptance criteria

## Mission

Create a white-label, extensible, multilingual marketplace foundation that makes it possible to launch different commerce verticals without maintaining separate identity, seller, catalog, trust, support, analytics and administration systems.

The first experience should feel natural to Persian-speaking users, work correctly in RTL, and switch cleanly to English and other LTR languages. White-labeling must be a configuration choice rather than a code fork for every brand.

## Target participants

- Buyers and guests browsing public listings.
- Sellers, shops, makers, hosts, restaurants, couriers and digital-goods providers.
- Marketplace operators, moderators, support staff and finance administrators.
- Developers and agents integrating through APIs, feeds and webhooks.
- External communities and services interacting through open standards.

## Product goals

### G1 — One identity, many commerce roles
A person can be a buyer, seller, host, maker, restaurant operator, courier or moderator without duplicate accounts. Roles are permission-scoped and can be combined.

### G2 — Multi-vendor commerce that is safe by default
A vendor can onboard, manage a storefront, publish listings, set inventory and fulfillment rules, receive attributable sub-orders, handle returns and see only their own customers/order data. The platform operator controls commissions, disputes, moderation and payout policy.

### G3 — Domain-specific transactions
Retail goods, accommodation bookings, food delivery, auctions and digital entitlements use separate state machines and policy rules. Shared payment orchestration must not erase the difference between a reservation, an auction settlement and a parcel shipment.

### G4 — WooCommerce as both migration source and live backend
Provide two first-class paths: (a) migrate products, variants, attributes, categories, media, customers, orders, coupons, reviews, tax/shipping configuration, SEO data and supported plugin metadata into the native platform; and (b) connect an existing WooCommerce store as a live headless backend while the marketplace's branded storefront runs on a different domain. Preserve source identifiers and financial history. Dry-run, capability checks, secure connection setup and reconciliation are mandatory.

### G5 — Rich product media
Product listings support conventional images and video, 360-degree image sequences, and actual GLB/GLTF 3D models. The viewer must have a fast poster/fallback, touch and keyboard controls, lazy loading, reduced-motion support and optional AR where supported.

### G6 — Persian-first, multilingual UX
Every component must support RTL and LTR. Locale controls document direction, text, number/currency/date formatting, validation messages, URL strategy, metadata and font selection. Persian digit display is a locale preference, not a data-storage format.

### G7 — Privacy-aware personalization
Landing imagery and merchandising can respond to explicit preferences stored in consented cookies and coarse country-level edge context. Personalization must be explainable, reversible, cacheable and non-sensitive. A visitor can use the site without accepting non-essential cookies.

### G8 — Open ecosystem
Public shops, products, collections and editorial posts can be published to approved ActivityPub/Fediverse surfaces. Public catalog data is exposed in structured formats for search engines and AI agents. Private order, payment, address and identity data is never federated.

### G9 — Flexible payments without unsafe custody
Support payment-provider adapters, split-payment and marketplace settlement flows, refunds, vendor commissions, gift cards and store credit. Keep a double-entry internal ledger. Keep card data with certified payment providers. x402 is an optional protocol for paid APIs, agent services or selected digital resources, not the default checkout rail.

### G10 — Operable, recoverable platform
Provide audit logs, security controls, anti-abuse limits, backup/restore, migration validation, observability and tenant isolation before adding high-risk marketplace verticals.

## Release-one acceptance criteria

A first usable release is complete only when all of the following are true:

1. A visitor can browse, search and filter a public catalog without signing in.
2. A buyer can create an account with the supported email/password flow. Phone OTP is a provider-backed option; it must not be simulated.
3. A seller can apply, be approved, create a store and publish a product with variants, images, price, inventory and shipping rules.
4. A buyer can add a product to a cart, calculate server-side totals and complete a sandbox checkout.
5. An order containing products from multiple sellers is split into seller-scoped sub-orders with a shared customer-visible order.
6. A seller cannot read another seller's private products, orders, customer details, payout details or messages.
7. The operator can moderate vendors/listings, manage refunds and view ledger entries.
8. RTL and LTR are both tested at mobile, tablet and desktop breakpoints.
9. Product media has a non-3D fallback; the page stays usable when a model file is missing or WebGL is unavailable.
10. The WooCommerce import can run twice without duplicating products/orders and reports records that could not be mapped.
11. All payment and webhook operations are idempotent and have audit trails.
12. The system can be restored from a tested backup in a non-production environment.
13. Automated tests cover buyer, vendor, admin and cross-tenant access control.
14. The preview is deployed separately; no existing Posmana domain or production data is touched.
15. A tenant can connect a WooCommerce backend at a different HTTPS domain from its storefront, pass a connection/permission/capability check, and browse products without exposing WooCommerce REST API secrets to the browser.
16. A headless storefront can maintain a cart and complete a sandbox checkout against that remote store using a supported Store API session/cart-token flow or a tested same-origin backend-for-frontend proxy.
17. WooCommerce product/order webhooks are signature-verified, deduplicated and reconciled; an unavailable backend cannot silently produce a false stock or payment-success state.

## Non-goals for the first release

- A full Airbnb, DoorDash, eBay, Steam or Etsy replacement in one launch.
- A universal cart spanning hotel bookings, restaurant deliveries, auctions and digital subscriptions.
- Holding raw card data or operating an unlicensed custodial wallet.
- Public user-deployed arbitrary Worker code.
- Precise visitor tracking, fingerprinting or hidden behavioral profiling.
- Unmoderated AI-written technical claims or product specifications.
- Copying third-party plugin source code, proprietary themes, product images or marketplace branding.

## Experience and performance goals

Use Google's current Core Web Vitals guidance as measurable targets on representative public product and category pages:
- LCP: 2.5 seconds or less.
- INP: under 200 milliseconds.
- CLS: under 0.1.

Measure real users and a repeatable synthetic test. Heavy 3D, chat and AI assets must be progressive enhancements rather than blockers for initial product content.

Reference: https://developers.google.com/search/docs/appearance/core-web-vitals

## Commercial and operational success measures

Instrument these before tuning them:
- catalog search-to-product-view rate;
- product-view-to-cart rate;
- checkout completion and payment failure rate;
- vendor approval and first-listing time;
- time to fulfill and cancel an order;
- refund and dispute rates;
- vendor payout reconciliation difference;
- 3D-model engagement and fallback rate;
- percentage of imported records reconciled;
- support first-response and resolution times;
- Core Web Vitals by locale, device and page class.

Set numeric business targets only after a baseline and product-market decisions exist.
