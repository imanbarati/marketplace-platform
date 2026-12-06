# Agent instructions

This repository is the independent white-label marketplace platform. Read `planning/marketplace-platform/README.md` first, then follow `planning/marketplace-platform/AGENTS.md` for the full engineering, security, privacy, localization, WooCommerce, media and deployment rules.

## Non-negotiable boundaries

- This repository is separate from `imanbarati/posmana-emdash-preview` and `imanbarati/posmana-cms`.
- Do not copy Posmana branding, production domains, customer/order data, deployment IDs, credentials or POS-specific demo content into this project.
- Build RTL-first, not RTL-only; Persian and English LTR are both first-class.
- Support both native commerce and a remote WooCommerce backend on a different domain, as well as a separate WooCommerce migration/import path.
- Keep EmDash for editorial content; use typed transactional storage for catalog, inventory, orders, bookings, payouts and ledger events.
- Do not deploy to production, change DNS/domains, enable real-money payments or add secrets without explicit approval.

For roadmap status, acceptance criteria and phase sequencing, update `planning/marketplace-platform/ROADMAP.md` and `HANDOFF.md` as implementation progresses.
