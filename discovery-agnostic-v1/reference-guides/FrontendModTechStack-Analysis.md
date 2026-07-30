# Modernized Frontend — Tech Stack Analysis

> **When to use this file:** Only if a modernized frontend repo was confirmed as available during the onboarding interview (`README.md` Section 5). If no modernized frontend repo exists for this project, this file does not apply — skip it entirely and note "Net-new implementation" in Feature descriptions where relevant.
>
> **Purpose:** This document maps business/UI domains to where they live — or don't yet exist — in the **modernized frontend**, so an agent can determine whether a capability is `Not started`, `Partial`, or `Complete` and cite the specific component(s)/route(s) backing that call.
>
> For the modernized **backend**, see `BackendModTechStack-Analysis.md`.
>
> **Project setup:** Replace every `[PLACEHOLDER]` section below with analysis of your actual modernized frontend repo. The structure is a template — add, remove, or rename sections to match your system.

---

## Snapshot Basis

> The clone is refreshed manually — re-pull `frontend-mod/` before relying on this for a live decision.

| Folder | Repo | Commit as analyzed |
|--------|------|--------------------|
| `frontend-mod/` (cloned to `scratchpad/frontend-repo`) | `https://github.com/nxt-costco-com/gdx-ux-cnsw-cart-spa` | `fac3f54660bbe02eb77ba5eb27d9c023654aa33b`, 2026-07-27 14:52:18 -0500, branch `main` |

**Scope note:** This repo serves multiple Costco sites/regions (env files like `.env.prd.usbc`, `.env.prd.cabc`, `.env.usbd`, `.env.tst.usbc`). `bc` = Business Consumer (costco.com), `bd` = Business Delivery (costcobusinessdelivery.com). Analysis below is scoped to the **bc (Business Consumer/costco.com)** path per the in-scope Epic (`journey.standardCart.bc.smallpack`); site-specific branches are called out inline where found (e.g. `isCanadaSite()`, `isUSASite()`, `FORM_SITE_USBC` defaults).

---

## Core Platform

- **Framework:** Next.js 15.5.21 (App Router, `src/app/[lang]/(customers)/...`), React 18.2 (`package.json`). `output: 'standalone'` in `next.config.mjs`.
- **Language:** TypeScript throughout (`tsconfig.json`, `.tsx`/`.ts` files exclusively in `src/`).
- **Component library:** Internal "Forge" component libraries — `@nxt-costco-com/forge-components`, `@nxt-costco-com/forge-digital-components`, `@nxt-costco-com/forge-design-tokens`, `@nxt-costco-com/forge-icons` (`package.json`). Built on MUI (`@mui/material` 6.4.11) underneath, but per `README.md` ("Abstractions" section), app code is expected to use Forge façade components, not MUI directly — "components that are called from within the application should be abstracted away from MUI implementation detail."
- **Styling:** Emotion CSS-in-JS (`@emotion/react`, `@emotion/styled`, `@emotion/cache`) plus MUI's `sx` prop pattern (seen throughout `CartProductTile.tsx`). Sass (`sass` devDependency) is present but Emotion/MUI `sx` is the dominant pattern observed.
- **State management:** TanStack Query (`@tanstack/react-query-devtools`, `openapi-react-query`) for server state via hooks under `src/hooks/api/`; React Context for domain state (`src/providers/auth`, `src/providers/cart`, `src/providers/pageConfig`, `src/hooks/useCheckoutExperience/CheckoutExperienceContext.tsx`, `src/hooks/useFeatureFlag/FeatureFlagContext.tsx`).
- **Forms:** Formik (`formik`) + Zod validation (`formik-validator-zod`, `zod`) — e.g. `src/components/PaymentMethods/CreditDebitPaymentMethod/creditCardSchema.validation.ts`.
- **Content/copy:** ContentStack headless CMS (`contentstack` SDK, `@contentstack/utils`, `@contentstack/live-preview-utils`). `README.md` states this explicitly: "Never hardcode user-facing strings in the application. All text content must be managed through ContentStack." A CMS-driven page-scaffold composition model layers on top (see next section).
- **API typing:** OpenAPI-generated types via `openapi-typescript` + `openapi-fetch` + `openapi-react-query` (`npm run codegen:cart`, `:itpayments`, `:gmp`, `:oms`, `:pcp`, `:shippingCalc` in `package.json`; generated schema files under `src/services/{cart,itpayments,gmp,oms,pcp,shippingCalc}/schema.d.ts`).
- **Auth:** Azure MSAL via the Forge wrapper (`useMSALUtils`, `useAuth as useMsalAuth` from `@nxt-costco-com/forge-digital-components`), with a custom cookie-based token endpoint (`/gettoken?type=azure`) and app-level `AuthProvider`/`AuthContext` (`src/providers/auth/AuthProvider.tsx`, `AuthContext.tsx`). Notably includes a documented short-term workaround for incident INC7444366 (forced fresh token fetch bypassing the underlying cache) — see comments in `AuthProvider.tsx` lines 33–91.
- **Observability:** OpenTelemetry (`@opentelemetry/*`, `@vercel/otel`) for tracing, `prom-client` for Prometheus metrics (served on port 9200 per `README.md`), `pino` for structured logging (`src/utils/serverLogger`, `src/utils/pino`), and LogRocket (`logrocket`, `logrocket-react`) for session replay.
- **i18n:** `next-i18n-router` (`src/constants/language/`), locales `en-us`, `en-ca`, `fr-ca` (per `README.md` ContentStack section and `generateStaticParams` in route files, e.g. `src/app/[lang]/(customers)/cart/(cart)/page.tsx`).
- **Testing:** Jest + React Testing Library + `jest-axe` for accessibility, configured in `jest.config.ts` (uses `jest-fixed-jsdom`, MSW for API mocking). Playwright configured in `playwright.config.ts` for E2E (`e2e/` directory). Storybook 8.6 + Chromatic for component/visual testing (`.storybook-workspace/`, hosted at `costco.chromatic.com`).
- **Deploy:** GCP — Docker image built via `Dockerfile`, pushed to GCP Artifact Registry (`gcp-gar-repo-gdx-cnsw-cart`), deployed via Kubernetes (`Deployment.yaml`, `service.yaml` show a `Deployment`/`Service` targeting GKE) and orchestrated via Argo CD (`gdx-argo-cnsw-cart-env`) with Terraform-provisioned infra (`gcp-gdx-tf-cnsw-cart-env`), per `README.md` "Related Repos."

### In-Repo Documentation Found

- `README.md` — local dev setup (HTTPS dev server, Redis, Docker), ContentStack string-management rules, Forge component-library linking instructions, NPM/Docker/ContentStack script reference, OpenTelemetry tracing setup.
- `RELEASING.md` — release process notes.
- `src/components/PageContentRenderer/README.md` — full page-scaffolding/CMS composition architecture (see next section).
- `src/hooks/api/README.md` — API hook conventions: three hook styles (OpenAPI-typed via `openapi-react-query`, standard TanStack Query, server-action wrapped), auth token injection pattern, Apigee X gateway error-unwrapping (`handleApigeeResponse`), mutation state naming conventions, cache invalidation guidance.
- `src/hooks/useFeatureFlag/README.md` — feature-flag provider usage pattern.
- `src/components/OrderConfirmation/readme.md` — order confirmation component notes.
- `scripts/README.md` — documents `getApiSchema.js`, ContentStack download/import scripts, translation audit script, proxy server script.
- `src/app/api/build/[[...apiParts]]/README.md` and `src/app/api/crossRegionCall/[[...apiParts]]/README.md` — proxy/build API route documentation.
- `grafana/README.md` — local Prometheus metrics testing guide.

---

## Where to Find Business Logic / UI Composition

This is a **CMS-driven, configuration-driven composition model**, documented in full in `src/components/PageContentRenderer/README.md`. Pages are not hand-assembled JSX for their body content. Instead:

1. A route's `page.tsx` fetches a **page scaffold** from ContentStack by development key (e.g. `PageScaffoldDevelopmentKeys.Cart`) via `getPopulatedPageScaffoldContent()` (`src/services/content/getPopulatedPageScaffoldContent.ts`).
2. The scaffold's `body_sections` are normalized into `PageScaffoldNormalizedComponent[]` — each carrying a `component_key` string (e.g. `PRODUCT_TILES`, `ORDER_SUMMARY`, `GLOBAL_NOTIFICATION`).
3. `prerenderContent.tsx` recursively prerenders special items (e.g. ad placements/espots via `DisplayGroupList`).
4. A page-specific **Renderer** (`CartPageRenderer.tsx`, `CheckoutPageRenderer.tsx`, `MembershipApplicationPageRenderer.tsx`) maps each normalized `component_key` to a concrete React component via a **ComponentMap** lookup table and renders it with `selectProps`/`shouldRender` functions that pull from page context.

This means a UI capability's presence/absence is governed in two places: (a) whether ContentStack has published a scaffold entry containing that `component_key`, and (b) whether the `component_key` exists in the relevant `ComponentMapping/*.ts` file. If a `component_key` is unmapped, it typically renders `PLACEHOLDER_COMPONENT` / `TempPlaceholder.tsx`.

**Authoritative index files** (start here for any UI-area lookup):

- `src/components/PageContentRenderer/ComponentMapping/cartPage.ts` — cart page component map (`GLOBAL_NOTIFICATION`, `PAGE_TITLE`, `EMPTY_CART_CONTENT`, `PRODUCT_TILES`, `PRODUCT_TILES_GROCERY`, `PROGRAM_HEADER`, `ORDER_SUMMARY`, `SAVED_FOR_LATER`).
- `src/components/PageContentRenderer/ComponentMapping/checkoutPage.ts` — checkout page component map (payment methods, membership item, address sections, order summary, pre-auth charge, etc. — see Component Tree below).
- `src/components/PageContentRenderer/ComponentMapping/confirmationPage.ts` — order confirmation component map.
- `src/components/PageContentRenderer/ComponentMapping/membershipPage.ts` — membership application component map.
- `src/components/PageContentRenderer/ComponentMapping/TempPlaceholder.tsx` — fallback placeholder component rendered for unmapped/unknown `component_key` values.
- `src/components/PageContentRenderer/CartPageRenderer.tsx`, `CheckoutPageRenderer.tsx` — the renderers that consume the maps.
- `src/providers/pageConfig/PageConfigProvider.tsx` — page-level config context (URLs, environment toggles like `disableAuthWorkaround`).

---

## Route → Page Mapping

All routes below live under `src/app/[lang]/(customers)/`.

| Legacy View | Modern Route | Modern Entry File | Status |
|-------------|--------------|-------------------|--------|
| Cart page | `/[lang]/cart` | `src/app/[lang]/(customers)/cart/(cart)/page.tsx` | **Built** — fetches CMS scaffold + page config + program header + math table + delivery-location + product-tile module settings + FSA config, wraps in `<Authenticated>`, renders `CartPageServer`. Note: comment in file states cart is intentionally restricted to authenticated users only ("we don't currently have a way to support anonymous carts"). |
| Cart item detail (single item route) | `/[lang]/cart/[id]` | `src/app/[lang]/(customers)/cart/(cart)/[id]/page.tsx` | Present — not inspected in depth this pass. |
| Checkout page | `/[lang]/checkout` | `src/app/[lang]/(customers)/checkout/(checkout)/page.tsx` | **Built** — delegates to `CheckoutServer` (`src/components/Checkout/CheckoutServer.tsx`), which determines checkout type (standard vs. membership) dynamically. |
| Checkout — standard variant | `/[lang]/checkout/standard` | `src/app/[lang]/(customers)/checkout/(checkout)/standard/page.tsx` | Present, explicit standard-checkout route. |
| Checkout — membership variant | `/[lang]/checkout/membership` | `src/app/[lang]/(customers)/checkout/(checkout)/membership/page.tsx` | Present (out of bc/smallpack scope; membership checkout is a separate flow). |
| Checkout — mock variant | `/[lang]/checkout/mock` | `src/app/[lang]/(customers)/checkout/(checkout)/mock/page.tsx` | Dev/test mock route — not production. |
| Order confirmation | `/[lang]/checkout/confirmation` | `src/app/[lang]/(customers)/checkout/confirmation/page.tsx` | **Built** — variant (STANDARD vs. MEMBERSHIP) resolved dynamically via the `enable_v2_standard_checkout_page` feature flag (see comments in file), delegates to `OrderConfirmationServer`. |
| Order confirmation — standard variant | `/[lang]/checkout/confirmation/standard` | `src/app/[lang]/(customers)/checkout/confirmation/standard/page.tsx` | Explicit standard route present. |
| Order confirmation — membership variant | `/[lang]/checkout/confirmation/membership` | `src/app/[lang]/(customers)/checkout/confirmation/membership/page.tsx` | Present (out of bc/smallpack scope). |
| Membership interrupt | `/[lang]/MembershipInterrupt` | `src/app/[lang]/(customers)/MembershipInterrupt/page.tsx` | **Built** — dedicated route; see also `src/components/MembershipInterruptHandler/` and `useMembershipInterruptRedirect` hook wired into checkout order summary. |
| Referral | `/[lang]/cart/referral` | `src/app/[lang]/(customers)/cart/referral/page.tsx` | Present. |
| Generic error | `/[lang]/GenericError` | `src/app/[lang]/(customers)/GenericError/page.tsx` | Present. |
| Logon form | `/[lang]/LogonForm` | `src/app/[lang]/(customers)/LogonForm/page.tsx` | Present. |
| Not found | `/[lang]/[...not-found]` | `src/app/[lang]/(customers)/[...not-found]/page.tsx` + `not-found.tsx` | Present. |
| Buy-again view | — | **No route found** | **Not started** — no `buy-again`/`buyagain` route or component directory found anywhere under `src/app` or `src/components`. |
| Account lists view | — | **No route found** | **Not started** — no dedicated "account lists" route found. `src/providers/myaccount` exists as a provider folder but no corresponding page route was located; likely served by a separate account-management app this repo links out to. |
| PDP/PLP add-to-cart CTA | — | **No route found** (out of repo) | **Not applicable to this repo** — this SPA is scoped to cart/checkout/confirmation; PDP/PLP presumably live in a separate product-browsing repo. `src/hooks/api/cart/useAddToCart.ts` exists as an API hook consumable by an external PDP/PLP, but no PDP/PLP page itself lives here. |
| Save-for-later view | Rendered in-page (cart) | `src/components/Cart/SaveForLaterList/SaveForLaterList.tsx`, mapped via `SAVED_FOR_LATER` in `cartPage.ts` | **Built** as an in-cart-page section (not a standalone route) — also `src/hooks/useSaveForLater/`. Gated by `enable_save_for_later` feature flag in checkout context (`EnableSaveForLaterKey`, `src/constants/contentStack.ts`). |
| Save-to-list | In-tile action | `src/components/CartProductTile/CartProductTileActions.tsx`, `__mocks__/handlers.savetolist.ts` | **Built** (mocked handlers present for testing; production wiring present in `CartProductTileActions.tsx`). |

---

## Component Tree by View

All paths relative to `src/components/` unless noted.

### Cart Page

```
CartPageServer (server component, src/components/Cart/CartPageServer.tsx)
└── CartPageRenderer (client) → cartPageComponentMap (ComponentMapping/cartPage.ts)
    ├── GLOBAL_NOTIFICATION  → Cart/ErrorManager/CartErrorManager
    ├── PAGE_TITLE           → Cart/CartTitle
    ├── EMPTY_CART_CONTENT   → Cart/EmptyCartContent/EmptyCartContent   (shouldRender: isCartEmpty)
    ├── PROGRAM_HEADER       → Cart/ProgramHeader/ProgramHeaderWithContext
    ├── PRODUCT_TILES / PRODUCT_TILES_GROCERY → CartItemList/CartItemList
    │     └── CartProductTile/CartProductTile.tsx  (per-item tile)
    │           ├── ProductTileImageSection.tsx
    │           ├── ProductTileDetailsSection.tsx
    │           ├── ProductTileQuantitySection.tsx
    │           ├── ShippingSection.tsx → ShippingMolecule (shipping method selector)
    │           ├── GiftMessageSection.tsx (+ DrawerManager/Drawers/GiftMessageDrawer)
    │           ├── LinkedFeesList.tsx
    │           ├── ItemLevelDiscount.tsx (via ProductTileDetailsSection)
    │           ├── PlainPackagingSection/ (checkout-only)
    │           ├── ProductDetailMembershipNotification.tsx
    │           ├── acknowledgements/AcknowledgementsSection.tsx (gift card / high-value / alcohol acks)
    │           ├── CartProductTileActions.tsx (remove, save-for-later, save-to-list)
    │           └── MoveToCartButton/ (save-for-later tile → move back to cart)
    ├── ORDER_SUMMARY        → Cart/CartOrderSummary/CartOrderSummary
    └── SAVED_FOR_LATER      → Cart/SaveForLaterList/SaveForLaterList
```

Mini-cart in header: not located under `src/components/Cart/` or `CartItemList/` — no dedicated "mini-cart"/"cart icon"/"header cart" component found in this repo. Likely lives in a separate global-header/shell repo this SPA is embedded into.

### Checkout Page

```
CheckoutServer (src/components/Checkout/CheckoutServer.tsx)
└── CheckoutFeatureFlagsServer (wraps children in FeatureFlagProvider; src/components/Checkout/CheckoutFeatureFlagsServer.tsx)
    └── CheckoutPageRenderer (client) → checkoutPageComponentMap (ComponentMapping/checkoutPage.ts)
        ├── PAGE_TITLE            → Checkout/CheckoutTitle
        ├── GLOBAL_NOTIFICATION   → Checkout/GlobalCheckoutNotification (marked for migration to CheckoutErrorManager — see Known Gaps)
        ├── PROGRAM_HEADER        → Cart/ProgramHeader/ProgramHeaderWithContext
        ├── PRODUCT_TILES / _GROCERY → CartItemList/CartItemList (isCheckout=true) → CartProductTile.tsx (shared with cart)
        ├── SHIPPING_ADDRESS      → AddressSection/ShippingAddressSection
        ├── BILLING_ADDRESS       → AddressSection/BillingAddressSection
        ├── ADD_ADDITIONAL_CARDHOLDERS_MEMBERSHIP → Checkout/AdditionalCardHolderSection/AdditionalCardHoldersContainer
        ├── BUSINESS_TAX_NOTIFICATION → BusinessTaxNotification/BusinessTaxNotification
        ├── DIGITAL_WALLET / DIGITAL_WALLET_EXPIRED_MEMBERSHIP → DigitalWallet/DigitalWalletContainer
        ├── SHOP_CARD             → GiftCards/ShopCardCard/ShopCardCard
        ├── GIFT_OF_MEMBERSHIP    → GiftCards/GiftOfMembershipCard/GiftOfMembership
        ├── CLICK_2_PAY           → PaymentMethods/ClickToPayMethod/ClickToPayContainer
        ├── CREDIT_CARD / CREDIT_CARD_WITH_AUTO_RENEW → PaymentMethods/CreditDebitPaymentMethod/CreditDebitPaymentMethod(WithAutoRenew)
        ├── CREDIT_OPTIONS        → PaymentMethods/CombinedPaymentMethodsContainer
        ├── AFFIRM_LITE           → PaymentMethods/AffirmPaymentMethod/AffirmPaymentContainer
        ├── PRE_AUTHORIZATION_CHARGE → PreAuthorizationCharge/index.tsx
        ├── AUTO_RENEW_US / AUTO_RENEW_CA → AutoRenewSelector (local) → Checkout/AutoRenew/CheckoutAutoRenew(InfoSection) or AutoRenewCA
        ├── PRODUCT_MEMBERSHIP_*  → Membership/Checkout/MembershipItemContainer
        └── ORDER_SUMMARY_GENERIC → OrderSummary/OrderSummaryContainer
              └── OrderSummary/CheckoutOrderSummary.tsx
                    ├── OrderSummary/EditMemberNumber/ (membership number edit)
                    ├── OrderSummary/ExecutiveRewardsMessage/ (exec member rewards calc)
                    ├── OrderSummary/OrderTotal/OrderTotal.tsx
                    ├── OrderSummary/PayerAuth3DSDataOnlyHiddenForm.tsx (3DS/payerAuth)
                    └── promo code input (PROMO_CODE_INPUT_ID, constants.ts) inline in CheckoutOrderSummary.tsx
```

### Order Confirmation Page

```
OrderConfirmationServer (src/components/OrderConfirmation/OrderConfirmationServer.tsx)
└── OrderConfirmationPageServer.tsx
    └── confirmationPageComponentMap (ComponentMapping/confirmationPage.ts)
        ├── ORDER_SUMMARY                       → OrderConfirmation/OrderDetails/index.tsx
        │     └── OrderConfirmation/OrderDetails/DisplayOrderItems.tsx
        ├── ORDER_CONFIRMATION_CONTENT          → OrderConfirmation/membership/OrderConfirmationMembershipContent.tsx
        └── ORDER_CONFIRMATION_STANDARD_CONTENT → OrderConfirmation/standard/OrderConfirmationStandardContent.tsx
              └── OrderConfirmation/standard/useStandardOrderConfirmation.ts
Supporting: OrderConfirmation/Welcome.tsx, OrderConfirmation/Footer/index.tsx,
            OrderConfirmation/AutoRenewMembership.tsx,
            OrderConfirmation/OrderConfirmationDigitalDataLayer.tsx (client-side analytics/tracking layer),
            OrderConfirmation/OrderConfirmationLoading.tsx
```

---

## Frontend ↔ Backend Wiring

No GraphQL. REST via two hook styles, documented in `src/hooks/api/README.md`:

1. **OpenAPI-typed hooks** (`openapi-react-query` + `openapi-fetch`) — the preferred/default approach for schema-described endpoints. Types are generated from downloaded OpenAPI schemas (`npm run codegen:*` in `package.json`) into `src/services/{cart,itpayments,gmp,oms,pcp,shippingCalc}/schema.d.ts`. Base client setup lives in `src/hooks/api/cart/useCartApiBase.ts`.
2. **Standard TanStack Query hooks** — used when wrapping a server action or when no OpenAPI schema is available (e.g. membership domain, `src/hooks/api/membership/`).

Auth: all hooks call `getToken()` from `useAuthContext` (never a legacy `useToken`, per the README's explicit note that it was deleted). Query hooks gate on `enabled: isAuthenticated && !isLoadingAuth`; cart OpenAPI hooks inject the token via an `openapi-fetch` middleware interceptor so token refreshes don't invalidate the query cache.

Many backend APIs sit behind an **Apigee X gateway**, which wraps upstream errors in its own fault envelope. `handleApigeeResponse` (`src/utils/apigee.ts`) is registered as an `onResponse` interceptor in `useCartApiBase.ts` to unwrap the envelope so hook consumers always see the typed service error directly (e.g. `error?.errors?.some(e => e.code === 'ERR_CART_NOT_FOUND')`).

Several checkout-adjacent concerns are proxied through this app's own Next.js route handlers rather than called directly from the browser — e.g. `src/app/[lang]/(customers)/checkout/api/payments/route.ts`, `.../checkout/api/submitOrder/route.ts`, `.../checkout/api/cyber/{microform,unified}/route.ts` (CyberSource payment tokenization), `.../checkout/api/gmp/quote/route.ts`. Some of these are explicit interim shims — see Known Gaps below.

---

## Known Gaps / Not Yet Implemented

| Area | File | Finding |
|------|------|---------|
| Quantity selector — Cart API wiring | `src/components/CartProductTile/ProductTileQuantitySection.tsx:126` | `// TODO: Implement Cart API for changing quantity` — quantity UI exists but the actual cart-mutation call is not wired at this line. |
| Item stock/quantity limits | `src/components/CartProductTile/CartProductTile.tsx:480` | `availableStock: 999, // Placeholder until https://dev.azure.com/CostcoWholesale/DigAPB/_workitems/edit/558874 is implemented` — hardcoded placeholder value pending a linked ADO work item. |
| Inventory stock count in notifications | `src/components/CartProductTile/useCartProductTileNotifications.ts:205` | `// TODO: AB#594642 Implement logic to get actual stock count from inventoryData when available` |
| Submit order — v2 Cart API | `src/app/[lang]/(customers)/checkout/api/submitOrder/route.ts:165` | `submitV2Order` function body is explicitly marked `TODO: Implement with the actual v2 Cart API client call` — the v2 code path referenced by `EnableV2SubmitOrderFrontendKey` is a stub pending the real client wiring. |
| Payments/Billing routes — interim shims | `src/app/[lang]/(customers)/checkout/api/payments/route.ts:24`, `.../billing/route.ts:24` | Both carry `TODO: REMOVE THIS ONCE THE ROUTE IS SUPPORTED`, indicating temporary proxy routes standing in for a not-yet-supported upstream route. |
| Auth token cache TTL workaround | `src/app/[lang]/(customers)/checkout/api/payments/getToken.ts:45`, `src/services/gmp/getToken.ts:51` | `// TODO: Reinstate this once we fix the 90 minute forced cache ttl` — known caching bug carried as a workaround. |
| Checkout steps recovery | `src/providers/cart/AddressVerificationProvider.tsx:47`, `src/hooks/useListenForSectionProceed.ts:22` | Both reference `AB#312257` — checkout step-state recovery logic is explicitly deferred/incomplete pending that ticket. |
| Global checkout notification — migration in progress | `src/components/Checkout/GlobalCheckoutNotification.tsx:35` | `TODO: Migration: Replace CheckoutNotification with CheckoutErrorManager and delete the old component` — dual/legacy notification component still in place. |
| Address book address type | `src/hooks/useAddressBook.ts:184-187` | Address ID not returned by the API and hardcoded to `''`; comment flags other unhandled response cases. |
| Warranty add-ons | *(no dedicated component found)* | Grep across `src/` for "warranty" only surfaces a mock handler fixture (`src/components/CartProductTile/__mocks__/handlers.ts`) — **no dedicated warranty add-on UI component was found.** Treat as **Not started** in the modernized frontend unless it's implicit in `ProductAttributesRenderer.tsx` (not confirmed). |
| Right-to-repair clause | *(no dedicated component found)* | Only hit found repo-wide is a ContentStack module-settings test fixture (`src/__tests__/entries/fr_ca/_module_settings-blt....json`) — no corresponding rendering component was located. **Not started / no clear home in code.** |
| Backorder/preorder UI | *(no dedicated component found)* | "Backorder"/"preorder" terms only appear in generated OpenAPI schema types (`src/services/{oms,pcp}/schema.d.ts`) and cart constants — no dedicated backorder/preorder badge or messaging component was found in `CartProductTile/` or `CartItemList/`. Possibly folded into `useCartProductTileNotifications.ts` generic notification codes, but not confirmed as a named capability. |
| Mini-cart in header | *(no component found)* | No mini-cart / header cart-icon component exists under `src/components/Cart/`, `Layout/`, or elsewhere in this repo — likely owned by a separate shell/header application this SPA is embedded into. |
| Buy-again view / Account lists view | *(no route or component found)* | No `buy-again` or "account lists" route/component exists anywhere in `src/app` or `src/components`. **Not started** in this repo (may live in a separate app). |
| Ship-to-multiple-addresses | *(no dedicated component found)* | No component, hook, or type reference to "ship to multiple addresses" / multi-shipment checkout was found beyond an unrelated stories/mocks hit. **Not started / no clear home in code.** |

### Feature-Flagged Off or In Progress

All flags below are ContentStack-driven runtime toggles (fetched via `getFeatureFlag`/`getCachedFeatureFlag` in `src/hooks/useFeatureFlag/FeatureFlagProvider.tsx`), defined as keys in `src/constants/contentStack.ts` and wired into checkout via `src/components/Checkout/CheckoutFeatureFlagsServer.tsx`. Their actual on/off state lives in ContentStack (not hardcoded in this repo), but the presence of a flag confirms the capability is gated/in-progress rather than unconditionally live:

| Flag / Condition | Affected Capability | Notes |
|-----------------|---------------------|-------|
| `enable_threatmetrix` (`EnableThreatMetrixScriptKey`) | ThreatMetrix device fingerprinting script | Content-gated; see `src/services/content/getEnableThreatMetrixScriptContent.ts`. |
| `enable_payer_auth_3ds_data_only` (`EnablePayerAuth3DSDataOnlyKey`) | 3DS/payerAuth data-only flow | Gates `OrderSummary/PayerAuth3DSDataOnlyHiddenForm.tsx`. |
| `enable_express_checkout` (`EnableExpressCheckoutKey`) | Express checkout | Flag exists in `checkoutFeatureFlagKeys`; no dedicated "ExpressCheckout" component was found in `src/components/` at this pass — likely still content/flag-scaffolded ahead of a UI implementation. Flag for human confirmation. |
| `enable_v2_submit_order_frontend` (`EnableV2SubmitOrderFrontendKey`) | Submit-order v2 API path | Backing implementation is an explicit TODO stub (see Known Gaps, `submitOrder/route.ts:165`) — flag exists but the v2 path it enables is unfinished. |
| `enable_affirm_payment_option` (`EnableAffirmPaymentOptionKey`) | Affirm ("buy now, pay later") payment option | Gates `PaymentMethods/AffirmPaymentMethod/AffirmPaymentContainer.tsx`. |
| `enable_v2_standard_checkout_page` (`EnableStandardCheckoutPageKey`) | Standard (non-membership) checkout/confirmation page variant | Confirmation route resolves STANDARD vs. MEMBERSHIP variant based on this flag (`checkout/confirmation/page.tsx` comments). |
| `enable_edit_membership_number` (`EnableEditMembershipNumberKey`) | Membership number edit in order summary | Gates `OrderSummary/EditMemberNumber/`. |
| `enable_save_for_later` (`EnableSaveForLaterKey`) | Save-for-later capability | Gates the `SaveForLaterList` flow in checkout context. |
| `enable_mandate_auto_renew` (`EnableMandateAutoRenewKey`) | Mandate (checkbox) auto-renew UI | US-only per explicit code comment in `checkoutPage.ts` (`AutoRenewSelector`) — Canada always renders the legacy `CheckoutAutoRenew` section regardless of flag value. |
| `enable_v2_checkout_api`, `enable_v2_checkout_shipping_address_api`, `enable_v2_checkout_order_summary_api`, `enable_v2_billing_address_proxy`, `enable_v2_payment_deletion_proxy` (various V2 keys) | Multiple checkout sub-APIs mid-migration to "v2" | All present in `checkoutFeatureFlagKeys` (`CheckoutFeatureFlagsServer.tsx`) — indicates an active, broad v1→v2 API migration in progress across shipping address, order summary, billing address, and payment deletion. |
| `enable_progressive_checkout_standard`, `enable_progressive_checkout_membership` | Progressive/staged checkout flow | Present as flags; staged-checkout-step logic also referenced in `useCheckoutExperience/progressiveCheckoutUtils.test.ts`. |
| `enable_in_auth_script`, `enable_server_verify_payments` | In-auth script / server-side payment verification | Present as flags in the checkout flag list; specific gated component not traced this pass. |

---

## Capabilities That Appear Fully Built

- **Cart item list rendering + shipping/quantity/remove/gift-message/linked-fees/acknowledgements** — `src/components/CartItemList/CartItemList.tsx` → `src/components/CartProductTile/CartProductTile.tsx` and its subcomponents (`ProductTileQuantitySection.tsx`, `ShippingSection.tsx`, `GiftMessageSection.tsx`, `LinkedFeesList.tsx`, `acknowledgements/AcknowledgementsSection.tsx`, `PlainPackagingSection/`).
- **FSA/CHD eligibility flag and member-only item flag** — computed directly in `CartProductTile.tsx` (`fsaEligible`, `chdEligible`, `memberOnly` derived from `productData.isFsa`, `isChd`, `isMembershipReqd`) and rendered via `ProductTileDetailsSection.tsx` / `ProductDetailMembershipNotification.tsx`.
- **Item-level discount display** — `src/components/CartProductTile/ItemLevelDiscount.tsx` + `getProductTileItemLevelDiscountData`/`normalizeItemLevelDiscountStatement` in `utils.ts`.
- **Gift card / high-value / alcohol acknowledgement gate** — `src/components/CartProductTile/acknowledgements/` (`registry.ts`, `gate.ts`, `store.ts`, `requirements/giftCardAck.ts`, `requirements/highValueAck.ts`).
- **Save-for-later and move-back-to-cart** — `src/components/Cart/SaveForLaterList/`, `src/components/CartProductTile/MoveToCartButton/`, `src/hooks/useSaveForLater/`.
- **Cart summary / math table** — `src/components/Cart/CartOrderSummary/CartOrderSummary`.
- **Checkout shipping/billing address display and edit** — `src/components/AddressSection/ShippingAddressSection.tsx`, `BillingAddressSection.tsx`, gated by `SHIPPING_ADDRESS`/`BILLING_ADDRESS` in `checkoutPage.ts`.
- **Payment methods: Credit/Debit, Click2Pay, Affirm, Costco Shop Card, Gift of Membership, Digital Wallet** — `src/components/PaymentMethods/{CreditDebitPaymentMethod,ClickToPayMethod,AffirmPaymentMethod}/`, `src/components/GiftCards/{ShopCardCard,GiftOfMembershipCard}/`, `src/components/DigitalWallet/`.
- **3DS/payerAuth hidden form** — `src/components/OrderSummary/PayerAuth3DSDataOnlyHiddenForm.tsx`.
- **Pre-authorization charge text** — `src/components/PreAuthorizationCharge/index.tsx`.
- **Order summary: promo code, membership number edit, retail delivery fee, non-member surcharge, executive rewards calc** — all confirmed in `src/components/OrderSummary/utils.ts` (`retaildeliveryfee` row builder line 611-617, `nonmembersurcharge` row builder lines 670-703) and `src/components/OrderSummary/{EditMemberNumber,ExecutiveRewardsMessage}/`.
- **Order confirmation: standard + membership content, order details, footer, welcome message, digital data layer tracking** — `src/components/OrderConfirmation/{standard,membership,OrderDetails,Footer}/`, `OrderConfirmationDigitalDataLayer.tsx`.
- **SMS opt-in** — `src/components/SmsOptIn/` (`index.tsx`, `useSmsOptInStorage.ts`).
- **Checkout-abandonment redirect** — `src/hooks/useCheckoutRedirectIfAbandoned.ts`: when the last item is removed from a checkout cart (204/`itemCount === 0`), the user is redirected back to the cart page. This is the closest match found to "abandoned cart" handling in this repo — it is a **UI redirect-on-empty-cart guard**, not a marketing/re-engagement abandoned-cart email or tracking event.
- **Auth (MSAL) sign-in/sign-out/token retrieval** — `src/providers/auth/AuthProvider.tsx`, `AuthContext.tsx`.

**Explicitly not found in this repo (flagged per task instructions):**
- **"myHealthmyData" related UI** — zero references anywhere in `src/` (not even a stub or name). Confirmed absent.
- **Order confirmation email trigger** — no client-side code triggers or references a confirmation email send; this is presumably a backend/OMS concern with no frontend hook in this repo.
- **Client-side abandoned-cart marketing/analytics event** — no event named or resembling "abandoned cart" for marketing/re-engagement purposes was found; only the checkout redirect-guard noted above.

---

## How to Use This Doc for a Feature's Modernization Status

1. Find the legacy component's domain/view in `LegacyTechStack-Analysis.md`.
2. Find the matching route, component tree entry, or known-gap row above.
3. Open the cited file(s) directly and confirm current behaviour — this doc is a snapshot, not a live truth source.
4. Classify as **Complete** (implemented, no open TODO/flag-off/placeholder at that spot), **Partial** (exists but flag-gated, stubbed, or has a documented known limitation), or **Not started** (nothing found after checking).
5. If the legacy behaviour is backend-driven, cross-reference `BackendModTechStack-Analysis.md` before writing the Feature's Modernization Status — a capability can be Complete on one side and Partial/Not-started on the other.
6. Write the Modernization Status line in the Feature's Background per the feature guide (§6), citing the specific file(s)/route(s) — never assert status without a citation.
