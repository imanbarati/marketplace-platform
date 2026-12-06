# Agent instructions — white-label marketplace

## First read
Before changing code, read:
- README.md in this planning directory;
- GOALS.md;
- ROADMAP.md;
- ARCHITECTURE.md;
- WOOCOMMERCE-MIGRATION.md;
- TEMPLATE-ADOPTION.md;
- HANDOFF.md;
- SKILLS.md.

## Repository boundaries
- This planning pack currently lives on a planning branch of the private Posmana EmDash preview repository. It is not yet the new marketplace repository.
- Do not merge this planning-only branch into the Posmana preview site's main branch.
- Do not edit or deploy posmana.com, its DNS, its live WordPress installation, its production credentials or posmana-cms.
- The intended marketplace repository is a separate, private, white-label project. Remove Posmana brand content and sample business data before making it public or inviting external contributors.
- Never copy production customer/order data into fixtures, issue comments, screenshots or AI prompts.

## Product rules
- RTL-first and multilingual, not RTL-only.
- Persian is the first-class locale. LTR must be a complete supported direction, not a visual afterthought.
- Use CSS logical properties (margin-inline, padding-inline, inset-inline, border-inline) and HTML dir/lang.
- Do not hard-code visible UI text. Use translation keys and locale formatting.
- Use Parastoo as a Persian font candidate, with tested fallbacks; check font license and glyph coverage.
- Keep white-label names, logos, domains, themes, colors and sender identities in tenant/brand configuration.
- Keep EmDash for editorial content; use typed transactional schemas for commerce.
- Keep booking, food delivery, auctions, physical orders and digital entitlements in distinct domains.

## Security and payments
- Treat the browser as untrusted. Recalculate prices, taxes, inventory, discounts and availability on the server.
- Enforce tenant and vendor scoping in every server query and mutation.
- Deny by default. Write tests for cross-tenant and cross-vendor access.
- Verify signatures on provider webhooks; persist event IDs and enforce idempotency.
- Use a double-entry ledger. Never overwrite historical ledger entries.
- Never store raw card PAN or CVV. Use hosted fields/provider tokens.
- Never implement custodial crypto-key storage as a shortcut.
- Keep x402 behind a separate adapter, testnet first, and do not conflate it with card checkout.
- Store OTPs as hashes with short expiry and attempt limits. Never log OTP values or SMS API credentials.
- Protect uploads and generated media with content-type validation, file-size caps, malware/safety checks and signed access where needed.
- Never put secrets in commits, fixtures, logs, prompts or issue comments.

## Privacy and AI
- Never persist raw IP addresses for personalization.
- Use coarse region only where necessary and permitted; never infer sensitive traits.
- Non-essential cookie preferences require consent and a reset mechanism.
- AI-generated imagery must be asynchronous, cached and moderated, with a neutral fallback.
- Never send private customer/order/support data to a generation or enrichment provider.
- Do not present AI-generated device specifications, compatibility or warranty claims as facts without a verified source and human review.
- Keep generated artwork editable and preserve prompt/model/license/provenance metadata.

## 3D and product media
- Support actual GLB/GLTF models and 360-degree image sequences as distinct types.
- Lazy-load the viewer; show a poster and a standard-image fallback.
- Include keyboard and touch controls, accessible labels, reduced-motion handling and file-size limits.
- Do not reuse the provided I90 product site's images, models or brand assets without permission.

## WooCommerce integration and migration
- Support both operating modes: migration into the native platform and a live remote WooCommerce backend behind a storefront on a different domain.
- Use documented Store API routes for supported customer-facing catalog/cart/checkout flows and REST API v3 for privileged server-side operations. Do not assume legacy posts/postmeta order storage.
- Never send WooCommerce REST consumer keys/secrets to browser code; keep them encrypted server-side and use least-privilege integration users.
- For a different-origin Store API cart, use the documented Cart-Token flow or a same-origin BFF. Do not assume cookies work across unrelated domains; configure only explicit trusted CORS origins and never wildcard CORS with credentials.
- Treat API-key authentication, buyer identity and cart tokens as separate security contexts. A cart token is not an account login credential.
- Verify WooCommerce webhook signatures, deduplicate deliveries, process asynchronously and reconcile missed events.
- Define one system of record per capability. Never dual-write an entity to both WooCommerce and native tables or infer live stock/payment success from stale cache/browser redirects.
- For migrations, be HPOS-aware; import in dry-run first; use stable source IDs, checkpoints and idempotency; preserve historical totals; and never mutate the source WordPress site during rehearsal.
- Do not migrate plaintext passwords, session cookies, API keys, OTP secrets or reset tokens.

## Engineering discipline
- Make small, reviewable commits and keep domain ownership clear.
- Every schema change needs an idempotent migration, rollback/compensation plan and tests.
- Every payment, order, booking, payout and auction state transition needs unit/integration tests.
- Add tests for authorization, replay, retries, race conditions, duplicate webhooks and currency rounding.
- Use queues/workflows for long-running work; do not keep an HTTP request open for image generation or bulk imports.
- Add structured logs and metrics without logging personal or payment secrets.
- Run lint, typecheck, unit tests, integration tests, accessibility checks and build before marking work complete.
- Use Google Modern Web Guidance for browser API, CSS, accessibility and performance decisions.
- Avoid adding dependencies when a platform API is sufficient; check dependency health and licenses.
- Update ROADMAP.md and HANDOFF.md when implementation state changes.

## Deployment gates
- Local development first.
- Preview deployment only after CI passes.
- Production deploys, public repository visibility, custom domains, DNS changes, payment mainnet, wallet custody and real-money payouts require explicit human approval.
- Never claim a deployment, migration, security review or test passed unless the result is observed and recorded.
