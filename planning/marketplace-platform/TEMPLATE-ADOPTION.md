# Template and reference adoption map

The templates are reference implementations and accelerators, not a requirement to combine every repository into one Worker. Extract small, tested patterns and keep the marketplace's domain model authoritative.

## Cloudflare templates

| Reference | Adopt | Where it fits | Constraints |
|---|---|---|---|
| x402-proxy-template | Payment-gated proxy pattern, protected-route policy, verification/facilitator boundary | Optional paid APIs, agent services and premium digital resources | Testnet first; not the ordinary product checkout; avoid blind proxying of payment or identity routes |
| workers-for-platforms-template | Dispatch-namespace and custom-hostname concepts | Possible future tenant custom code or isolated storefront execution | The linked template README says it is no longer maintained. Workers for Platforms itself has a paid plan. Do not use as MVP hosting |
| internal-sites-template | Its newer internal static-site deployment flow only if an internal vendor microsite tool is needed | Internal operator tools, not public marketplace storefronts | It is designed for Access-protected internal sites and still uses Workers for Platforms |
| text-to-image-template | Workers AI image generation request/response pattern | Async marketing imagery, campaign art and seller content suggestions | Generation can take seconds; enqueue, cache in R2 and show a fallback. Never generate on every HTML request |
| saas-admin-template | Admin dashboard layout, data table, validation and subscription/customer UI patterns | Operator and vendor control planes | Reuse interaction patterns; adapt permissions, RTL, audit and design tokens |
| multiplayer-globe-template | Durable Object + WebSocket presence synchronization | Optional anonymized live activity map or event presence | Its demo places visitors using request IP geolocation. Use coarse country/region only, aggregate counts and explicit disclosure; do not broadcast exact location or stable visitor IDs |
| agent-visibility-template | Public agent discovery, Markdown views, llms.txt, JSON index, JSON-LD and content-signal patterns | Public product/catalog discoverability | Prefer this maintained template over the older commerce-llms-txt-template; filter private, unpublished and seller-restricted data |
| commerce-llms-txt-template | Historical reference for product-feed enrichment and caching | Compare only | Its README says it is no longer maintained and points to agent-visibility-template |
| durable-chat-template | Durable Object SQL + WebSocket chat-room pattern | Buyer/vendor support chat, booking threads and delivery communication | Add authenticated room access, retention, report/block and moderation before release |
| email-sending-template | Authenticated transactional email binding pattern | Verification, order receipts, invoices, vendor alerts | Its sample endpoint sends a fixed message; adapt as a server-side allowlisted template service, not an open relay |
| email-routing-template | Inbound Email Worker and sender allowlist | Support/contact inbox routing | Keep inbound routing separate from outbound transactional mail; validate envelope sender and fail closed |

### Sources
- https://github.com/cloudflare/templates/tree/main/x402-proxy-template
- https://github.com/cloudflare/templates/tree/main/workers-for-platforms-template
- https://github.com/cloudflare/templates/tree/main/internal-sites-template
- https://github.com/cloudflare/templates/tree/main/text-to-image-template
- https://github.com/cloudflare/templates/tree/main/saas-admin-template
- https://github.com/cloudflare/templates/tree/main/multiplayer-globe-template
- https://github.com/cloudflare/templates/tree/main/agent-visibility-template
- https://github.com/cloudflare/templates/tree/main/commerce-llms-txt-template
- https://github.com/cloudflare/templates/tree/main/durable-chat-template
- https://github.com/cloudflare/templates/tree/main/email-sending-template
- https://github.com/cloudflare/templates/tree/main/email-routing-template

## Cloudflare-specific implementation notes

### Workers for Platforms
The linked public starter is explicitly marked unmaintained; its README recommends internal-sites-template for that starter use case. That is not equivalent to a public marketplace tenant platform. The official Workers for Platforms pricing page currently lists a $25/month paid plan with usage quotas and overage costs. Treat custom tenant Worker execution as a later costed feature.

Pricing: https://developers.cloudflare.com/cloudflare-for-platforms/workers-for-platforms/reference/pricing/

### x402
Cloudflare documents x402 as HTTP 402-based payment negotiation. The current Cloudflare documentation describes PAYMENT-REQUIRED and PAYMENT-SIGNATURE headers for version 2. The x402 proxy example in the templates repository demonstrates protected-route proxying and stateless paid access. Use an adapter and a testnet environment before any mainnet switch.

- https://developers.cloudflare.com/monetization-gateway/x402/
- https://developers.cloudflare.com/agents/tools/payments/x402/

### Image generation
Treat the text-to-image template as a background job pattern. Store prompt template, provider/model, generation status, safety result, asset ID, expiration and tenant ownership. Use a neutral fallback on cache miss. Apply per-tenant and per-user spend caps.

### Presence globe
The reference template uses visitor IP geolocation supplied on the request. The marketplace must not show a live precise location for a person. Aggregate counts by coarse region, use a minimum aggregation threshold, and allow the feature to be disabled.

## 3D product experience

The I90 page supplied by the user is a visual benchmark, not a verified source of reusable assets or code. Support both:
- interactive 3D models (GLB/GLTF, with USDZ/AR handoff where appropriate);
- 360-degree photo spin (a sequence of optimized stills).

The 3D affordance should be visible in the media thumbnails. The viewer must support touch/drag/keyboard, reduced motion, a poster image and an accessible description. The viewer should only download the model when needed.

Reference product-media guidance:
- https://help.shopify.com/en/manual/products/product-media/product-media-types
- https://shopify.dev/docs/storefronts/themes/product-merchandising/media/media-ux

## Google Modern Web Guidance

Install the current GoogleChrome agent skill pack in the target repository:

\`\`\`bash
npx modern-web-guidance@latest install
npx modern-web-guidance@latest search "RTL CSS logical properties"
npx modern-web-guidance@latest search "accessible responsive product gallery"
npx modern-web-guidance@latest search "WebGL progressive enhancement reduced motion"
npx modern-web-guidance@latest legacy-scan .
\`\`\`

The project's browser-compatibility policy must choose a Baseline target and provide fallbacks for features that are not widely interoperable. Prefer native browser platform features over unnecessary JavaScript. Review the guidance package's telemetry and disable it with DISABLE_TELEMETRY=1 if the team does not want anonymous usage telemetry.

Repository: https://github.com/GoogleChrome/modern-web-guidance
Documentation: https://developer.chrome.com/docs/modern-web-guidance/get-started

## Fonts and RTL/LTR

Use Parastoo as the first Persian display/body candidate, with Vazirmatn or another tested Persian fallback and a separate Latin family such as Inter. Confirm actual glyph coverage, weights, variable/static files, licensing and loading behavior before shipping. Avoid one-font-fits-all assumptions.

Font reference: https://fonts.google.com/specimen/Parastoo

## Persian sales infographic → motion graphic

Interpret the MiniMax / "Farsi infographic to motion graphic" request as an optional campaign-production workflow:
1. Input an approved product brief and verified technical source.
2. Generate a Persian-first infographic layout and copy draft.
3. Keep text, product photo, annotations, logos and background as separate layers.
4. Human review of all claims, prices, warranty, compatibility and legal wording.
5. Export an editable SVG/HTML asset plus a motion storyboard.
6. Render animation from approved layers (e.g. SVG/CSS/Lottie/video pipeline).
7. Store source, model/provider, prompt, license and approval metadata.

Keep the provider abstract until the exact MiniMax API/model and terms are confirmed. Never invent device specifications from a product image.
