# Project Context

> This file is populated during the onboarding interview defined in `README.md` Section 5. Update it at the start of every new project. All agents read this file to understand which sources are available and how to adapt their workflow accordingly.

---

## Project Identity

**Project name:** `Universal Cart & Checkout (UCC)`
**Primary goal:** `Feature parity / migration` — replatforming the legacy Costco cart/checkout experience onto the modernized backend and frontend.
**Confirmed in-scope areas:** The `smallpack` Epic only, on the **bc (Business Consumer, costco.com)** site — i.e. every view/component under `journey.standardCart.bc.smallpack.*` as enumerated in the project's Feature backlog sheet (buy again, account lists, product page/listing, standard cart, standard checkout, order confirmation, and related events). The **bd (Business Delivery, costcobusinessdelivery.com)** site and sibling Epics (e.g. largePack, freight) are out of scope for now.
**Work item tracker:** `Azure DevOps`
**Delivery methodology:** `Agile/Scrum`

---

## Epics

| Epic path | Vertical key | Status | Notes |
|-----------|-------------|--------|-------|
| `journey.standardCart.bc.smallpack` | `smallpack` | New | Business Consumer (bc) site only. Sibling site `bd` and sibling epics (largePack, freight, etc.) are out of scope for this phase. |

---

## Source of Truth

**Legacy codebase available?** `Yes`
- Location: `/Users/austin.dircks/Desktop/discovery-copilot/ecommerce-web` (local, added to this workspace as an additional working directory)
- Tech stack: To be confirmed via `LegacyTechStack-Analysis.md` — initial directory scan shows a multi-module solution (`WebCommerce`, `CommerceSearch`, `CommonUtilities`, `CostcoCommons`, `CostcoFeed*`, `CostcoWebApp`, `WMB`, `WMQ`, `Infrastructure`) with an `azure-pipelines.yml` build.

**Modernized backend repo available?** `Yes`
- Location: `https://github.com/nxt-costco-com/gdx-svc-bskt-cart-api` (cloned to scratchpad for analysis; not modified)
- Tech stack: Java / Gradle service (initial scan: `build.gradle`, `openapi.yaml`, `admin_openapi.yaml`, Liquibase, Helm chart, Dockerfile) — full detail pending `BackendModTechStack-Analysis.md`.

**Modernized frontend repo available?** `Yes`
- Location: `https://github.com/nxt-costco-com/gdx-ux-cnsw-cart-spa` (cloned to scratchpad for analysis; not modified)
- Tech stack: Next.js / TypeScript SPA (initial scan: `next.config.mjs`, `package.json`, `tsconfig.json`, Playwright/Jest tests, env files per site/region: `usbc`, `cabc`, `usbd`, `tst.usbc`, etc. — confirms the bc/bd, US/CA site split) — full detail pending `FrontendModTechStack-Analysis.md`.

---

## Personas

| Label | Role | Context | Primary goal |
|-------|------|---------|-------------|
| `Member` | Authenticated Costco.com (bc) shopper | Standard, logged-in member purchasing smallpack (parcel-shipped) items on costco.com | Complete a purchase through cart and checkout successfully |

---

## Notes

- **Client data compliance:** This project involves Costco client source code (legacy `ecommerce-web` repo and both `nxt-costco-com` modernized repos). Written client agreement for AI-assisted development on this codebase was confirmed by the user (Austin Dircks) on 2026-07-27. Per Improving policy, this consent should be re-verified if the engagement scope changes or a new repo is added.
- **Backlog structure source:** The Epic's Feature list was provided as a flat list of dot-path strings (from a Google Sheet, pasted directly rather than fetched). Every line in that list is authored as its own Feature — including deeply nested paths (up to ~9 segments) — using parent/child Feature relationships rather than treating deeper nesting as User Stories. This required updating the naming convention in `feature-writing-reference.md` §3 beyond its generic placeholder depth guidance (see that file's Notes).
- **Site segment (`bc`/`bd`):** `bc` = Business Consumer (costco.com), `bd` = Business Delivery (costcobusinessdelivery.com). Only `bc` is in scope for the `smallpack` Epic at this time; `bd` is in scope for the project as a whole but not this Epic.
