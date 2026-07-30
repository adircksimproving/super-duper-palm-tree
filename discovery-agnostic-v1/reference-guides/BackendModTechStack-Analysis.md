# Modernized Backend — Tech Stack Analysis

> **When to use this file:** Only if a modernized backend repo was confirmed as available during the onboarding interview (`README.md` Section 5). If no modernized backend repo exists for this project, this file does not apply — skip it entirely and note "Net-new implementation" in Feature descriptions where relevant.
>
> **Purpose:** This document maps business domains to where they live — or don't yet exist — in the **modernized backend**, so an agent can determine whether a capability is `Not started`, `Partial`, or `Complete` and cite the specific file(s)/endpoint(s) backing that call.
>
> For the modernized **frontend**, see `FrontendModTechStack-Analysis.md`.
>
> **Scope note:** This repo (`gdx-svc-bskt-cart-api`, the "Basket Cart API") is the backend for the in-scope Epic `journey.standardCart.bc.smallpack` — Business Consumer (costco.com), standard-cart, smallpack (parcel-shipped) fulfillment. Its own `README.md` describes it as: "Source code repository for the Basket Cart API. It handles all backend services related to the shopping cart experience—managing cart contents, processing checkout, and submitting orders." The OpenAPI spec's contact block confirms ownership: `Universal Cart and Checkout (UCC) Team`, `ucc@costco.com` (`openapi.yaml:8-11`).

---

## Snapshot Basis

> The clone is refreshed manually — re-pull `backend-mod/` before relying on this for a live decision.

| Folder | Repo | Commit as analyzed |
|--------|------|--------------------|
| `backend-repo/` | `https://github.com/nxt-costco-com/gdx-svc-bskt-cart-api.git` | `f6a51cee667de2622d465c23dfd006e110323ba9`, `2026-07-27 10:53:51 -0500`, branch `main` |

---

## Core Platform

> Document the key frameworks, language, database, and infrastructure choices for the modernized backend.

- **Language/Framework:** Java / Spring Boot 3.x. Confirmed via `spring-boot-starter-oauth2-resource-server` and `spring-boot-testcontainers` dependency aliases (Boot-3-only artifacts) in `build.gradle:60,126` and `gradle/libs.versions.toml:56,70`. Runtime container image is `us-docker.pkg.dev/.../gdx-java-25:v1.0.1` (`Dockerfile:1`), implying a JDK 25 runtime. Exact Spring Boot / library versions are pinned via an external Gradle version catalog/BOM (`libs.basket.platform`, resolved from the `gdx-lib-bskt-core` GitHub Packages registry declared in `settings.gradle:6-14,21-28`) — not visible inside this repo, so exact point versions could not be confirmed from this clone alone. Virtual threads are enabled (`src/main/resources/application.yml:4-6`, `spring.threads.virtual.enabled: true`).
- **Database:** Google Cloud Spanner — `implementation libs.basket.starter.spanner` (`build.gradle:51`), Spanner-specific Liquibase changelogs at `liquibase/spanner/changelogs/`. A parallel BigQuery changelog set also exists at `liquibase/bigquery/changelogs/` (likely for analytics/reporting replication of cart data, not the primary transactional store).
- **Migrations:** Liquibase. Two changelog trees: `liquibase/spanner/changelog.yaml` (28 changesets, `0001_cart_tables.sql` through `0028_add_availability_details.sql`) and `liquibase/bigquery/changelog.yaml` (mirrors most of the same changes for BigQuery). Wired into the build as `runtimeOnly files("liquibase")` (`build.gradle:113`) for local/test runs.
- **Messaging:** Google Cloud Pub/Sub — `implementation libs.gcp.pubsub.starter` platform `libs.gcp.dependencies` (`build.gradle:99-100`). Configured producers/subscribers are defined in `src/main/java/com/costco/basket/cart/config/pubsub/PubSubProperties.java:35-53`: producers `createCheckoutProducer` and `orderStatusEmailEnrichedProducer`; subscriber `checkoutOrderSuccessSubscriber`. No abandoned-cart or "myHealthmyData" topics are declared anywhere in this class or in `application.yml`.
- **Resilience/Observability:** Resilience4j (`resilience4j-spring-boot3`, `resilience4j-micrometer`, BOM `libs.resilience4j.bom`, `build.gradle:48,57-58`). OpenTelemetry Java agent injected at the container level (`Dockerfile:373-377`, `OTEL_OPTS`). Micrometer tracing bridged to OTel with Zipkin/Brave reporter (`build.gradle:63-64`). Prometheus + Grafana wired for local/dev via `docker/prometheus/prometheus.yaml` and `docker/prometheus/grafana-dashboard-checkout-api.json`. Spring Boot Actuator health indicators cover readiness, Spanner, and `cart-pubsub` (`src/main/resources/application.yml:96-108`).
- **API contract:** OpenAPI-first with Spring code generation. Two specs at repo root: `openapi.yaml` (public/customer-facing Basket Cart API, v1.0.0, base path `/basket/cart/api/v2`) and `admin_openapi.yaml` (internal admin/ops API). `build.gradle:184-244` auto-discovers every `*openapi.yaml` file and runs the `org.openapi.generator` Gradle plugin (generator `spring`, `interfaceOnly: true`) to produce interfaces (`CartApi`, `CheckoutApi`, `PaymentApi`, `OrderApi`, etc.) that hand-written controllers implement (e.g. `CartController implements CartApi` at `src/main/java/com/costco/basket/cart/controller/CartController.java:36`). Order/order-confirmation XML interop with the legacy OMS mainframe is handled via JAXB-generated classes from XSDs (`WebOrder.xsd`, `OrderConfirm.xsd`, `ConfiguredProduct.xsd`, `AppleCareTermsAccepted.xsd`, `OrderEdit.xsd` — `build.gradle:252-274`).
- **Auth:** OAuth2 resource server validating inbound JWTs (`spring-boot-starter-oauth2-resource-server`, wired in `src/main/java/com/costco/basket/cart/config/SecurityConfig.java:26-52`). Stateless (no sessions, CSRF disabled). Auth enforcement is itself a flag: `costco.security.authentication-enabled` (default `true`); when set `false` the app installs an `UnverifiedJwtAuthenticationFilter` that parses bearer tokens without signature verification — explicitly documented as non-prod-only (`SecurityConfig.java:41-48`, `application.yml:120-124`). Outbound calls to downstream adapters (catalog, identity, payments, etc.) use OAuth2 client-credentials grants configured per-provider in `application.yml:11-49`.
- **Deploy:** Docker + Kubernetes (GCP GKE), via Helm. `Dockerfile` builds a non-root (`appuser`, UID/GID 2000) image from an internal base (`gdx-java-25`), exposes `8080`/`9080`. `helm-chart/Chart.yaml` (`gdx-svc-bskt-cart-api-chart`, v0.0.4) depends on a shared `gdx-regional-api` chart pulled from an OCI registry hosted on GCR (`gcr.io/p-609-prd-plt-infra-gke`), confirming GCP/GKE as the target platform.
- **Tests:** JUnit 5 platform + Spock/Groovy (Groovy 4.0.30 pinned in `build.gradle:335-339`). Test stack includes REST-Assured, Testcontainers (incl. a Spock module), ArchUnit (architecture rule enforcement), a mock-OAuth library for JWT-secured endpoint tests, and a custom test-log-forwarder plugin. 80% JaCoCo line coverage is enforced as a build gate (`build.gradle:309-325`).

### In-Repo Documentation Found

> List any README, architecture docs, or ADR files found in the repo that provide important context.

- `README.md` — one-paragraph repo description; explicitly defers full documentation to an external GitHub Pages site (`https://fantastic-chainsaw-3jvv349.pages.github.io/backend`) not accessible from this clone.
- `work/README.md` — notes that `work/` is a gitignored scratch directory for developers; no product content.
- `.github/copilot-instructions.md` — 4 lines, minimal AI-assistant guidance (not a functional spec).
- `.github/git-commit-instructions.md` — 8 lines, commit message conventions only.
- `.github/instructions/liquibase.instructions.md` — 64 lines, conventions for writing Liquibase changesets (naming, structure) — useful if authoring stories that touch schema, not for business-rule discovery.
- `src/main/resources/xsd/readme.md` — 21 lines, explains the JAXB/XSD generation setup for OMS WebOrder/OrderConfirm/ConfiguredProduct XML interop.
- `src/test/groovy/com/costco/basket/cart/traits/README.md` — 4 lines, notes on Spock test traits.
- `requests/*.http` — not documentation per se, but a useful set of working example requests (IntelliJ HTTP Client format) covering membership cart flows: add business membership, get order confirmation, get membership cart/checkout summary, place order with credit card / gift-of-membership / Click2Pay / digital wallet / shop card, set shipping address, add/delete promotions, add various membership item types.

**Note for authoring:** the repo's own documentation is thin. The authoritative source for business rules in this repo is the code itself (workflows/activities/rules packages below), not committed docs.

---

## Where to Find Business Logic

> Describe the primary layers where business logic lives and their folder locations.

| Layer | Location | Role |
|-------|----------|------|
| Controller | `src/main/java/com/costco/basket/cart/controller/` (`CartController`, `CartItemsController`, `CheckoutController`, `CheckoutsPaymentsController`, `FulfillmentController`, `HybridCartController`, `OrderController`, `PromotionController`, `AdminController`) | Thin layer implementing OpenAPI-generated interfaces (e.g. `implements CartApi`, `implements OrderApi`); delegates to services/workflows. |
| Service | `src/main/java/com/costco/basket/cart/service/` (e.g. `CartService`, `CartAddressService`, `FraudService`, `PaymentMethodService`, `PaymentHistoryService`, `FeatureFlagService`, `SiteControlledInventoryService`, plus `service/membership/`, `service/payment/`, `service/product/`, `service/wallet/`, `service/experience/`) | Domain logic, cross-cutting lookups, feature-flag evaluation, fraud handling. |
| Repository / Data Access | `src/main/java/com/costco/basket/cart/repository/` (`CartRepository`, `CartItemRepository`, `CartAddressRepository`, `CartPromotionRepository`, `CartItemPromotionRepository`, `PaymentMethodRepository`, `PaymentHistoryRepository`, `WebOrderRepository`) with entities in `.../entity/` (Spanner-mapped: `CartEntity`, `CartItemEntity`, `CartItemFulfillmentEntity`, `CartOwnerDataEntity`, `PaymentMethodEntity`, etc.) | Spring Data Cloud Spanner persistence. |
| Workflow / Orchestration | `src/main/java/com/costco/basket/cart/workflow/` — top-level workflows (`AddToCartWorkflow`, `SubmitOrderWorkflow`, `CalculatePriceWorkflow`, `CheckoutSummaryWorkflow`, `MembershipWorkflow`, `DeleteCartItemsWorkflow`, `UpdateCartItemWorkflow`, `PaymentsWorkflow`, `ProductValidationWorkflow`) plus `workflow/activities/**` (dozens of single-purpose activities, organized by domain: `add/`, `cart/`, `fraud/`, `fulfillment/`, `inventory/`, `member/`, `order/checkout/`, `order/payment/`, `order/publish/`, `owner/`, `payments/{click2pay,creditcard,digitalwallet,giftofmembership,promotions,shopcard}/`, `price/`, `product/validation/`, `restrictions/`). Built on an internal orchestration framework (`com.costco.basket.helium`, i.e. `libs.basket.starter.helium`). |
| Rules / Policy | `src/main/java/com/costco/basket/cart/rules/` — conditional-dispatch layer selecting which activity/behavior applies per line-of-business or cart type, mirrored under `activity/{add,cart,fraud,fulfillment,order,owner,payment,price,publish,restrictions,validation}/`, plus `rules/model/` (displaytype, fulfillment, payment dispatch) and `rules/error/payment/`. |
| External Adapters | Not vendored in this repo — pulled as published libraries (`libs.catalog.price.adapter`, `libs.catalog.product.adapter`, `libs.catalog.promotions.discounts.adapter`, `libs.catalog.promotions.promocode.adapter`, `libs.identity.addressbook.adapter`, `libs.identity.loyalty.adapter`, `libs.identity.payments.adapter`, `libs.identity.preference.adapter`, `libs.identity.savedpayments.adapter`, `libs.identity.wallet.adapter`, `libs.identity.membership.status.adapter`, `libs.item.fee.adapter`, `libs.item.inventory.adapter`, `libs.item.site.inventory.adapter`, `libs.item.salestax.adapter`, `libs.item.shippingcalculation.adapter`, `libs.order.ordernumber.adapter`, `libs.order.history.adapter`, `libs.membership.fee.adapter`, `libs.threatmetrix.adapter`, `libs.wcs.cart.adapter` — all declared in `build.gradle:76-96`). This repo consumes their generated client interfaces directly (e.g. `com.costco.basket.adapters.rest.wcs.cart.api.CartItemsApi`, `com.costco.basket.adapters.rest.identity.loyalty.model.WelcomeMessageResponseDTO`, seen in `HybridCartService.java` and `OwnerActivity.java`). |
| Mapping | `src/main/java/com/costco/basket/cart/mapper/` (MapStruct-based DTO↔domain mapping), `oms/` package (`oms/order/{address,detail,header,payment}/`) builds the legacy-OMS-bound `WebOrder` XML payload. |

---

## Endpoint Index

> List the key API endpoints by domain. Derived from the OpenAPI spec or controller annotations. Add rows for every in-scope domain.

All paths below are declared in `openapi.yaml` unless noted. Base servers: local `http://localhost:8080`; non-prod `https://api-tst.np.gdx.cc-costco.com/basket/cart/api/v2`; prod `https://gdx-api.costco.com/basket/cart/api/v2` (`openapi.yaml:13-19`).

| Domain | Endpoints | Controller |
|--------|-----------|-----------|
| Cart (v2) | `DELETE /cart/{cartId}` (`deleteCart`), `POST /cart-router` (`processCartItemViaRouter`), `GET/POST /cart/items` (`getActiveCartItems`, `addItemsToCart`), `GET /cart/summary` (`getCartSummary`), `GET /carts/{cartId}/summary` (`getCartSummaryById`), `GET/POST /carts/{cartId}/items` (`getCartItems`, `deleteCartItems`), `PATCH /carts/{cartId}/items/{itemId}` (`updateCartItemQuantity`), `PATCH /carts/{cartId}/items/{itemId}/fulfillment` (`updateCartItemFulfillment`) | `CartController` (`implements CartApi`), `CartItemsController` (`implements CartItemsApi`) |
| Hybrid Cart (WCS↔UCC transition) | Not enumerated as top-level paths in `openapi.yaml` (interface is `HybridCartApi`); implemented in `HybridCartController implements HybridCartApi` | `HybridCartController` |
| Membership Cart (deprecated v1 checkout path — see Deprecated section) | `GET/PUT /membership` (`getMembershipCart`, `addMembershipCart`), `PUT /membership/item` (`addItemToMembershipCart`), `PUT /membership/fulfillment/shipping-address` (`setShippingAddressInMembershipCart`), `POST /membership/items` (`addItemToMembershipCartDeprecated`, **explicitly `deprecated: true`**, `openapi.yaml:294`), `GET /membership/checkout-summary` (`getMembershipCheckoutSummary`), `POST /membership/order` (`placeOrderForMembershipCart`), `POST /membership/promotions` / `DELETE /membership/promotions/{promoCode}` (`addPromotion`/`deletePromotion`) | `CartController`, `PromotionController` |
| Checkout / Checkout Items (v2) | `GET /checkouts/summary` (`getCheckoutSummary`), `PUT /checkouts/{cartId}/membership/number` (`updateMembershipNumber`), `GET/POST /checkouts/{cartId}/items` (`getCheckoutItemsById`, `deleteCheckoutItems`), `PATCH /checkouts/{cartId}/items/{itemId}` (`updateCheckoutItem`), `PATCH /checkouts/{cartId}/items/{itemId}/fulfillment` (`updateCheckoutItemFulfillment`), `PATCH /checkouts/{cartId}/terms-acknowledgement` (`updateCheckoutCartTermsAcknowledgement` — alcohol age-restriction ack) | `CheckoutController` (`implements CheckoutApi`) |
| Shipping / Fulfillment (v2) | `GET/PUT /checkouts/{cartId}/shipping-address` (`getCheckoutShippingAddress`, `setShippingAddressInCart`), `POST/GET /checkouts/{cartId}/fulfillments` (`addFulfillment`, `getFulfillments`), `GET/DELETE /checkouts/{cartId}/fulfillments/{fulfillmentId}` (`getFulfillment`, `deleteFulfillment`), `GET/PUT /checkouts/{cartId}/fulfillments/{fulfillmentId}/address` (`getFulfillmentAddress`, `setFulfillmentAddress`), `GET/PUT/DELETE /checkouts/{cartId}/fulfillments/{fulfillmentId}/gift-message` | `FulfillmentController` (`implements FulfillmentApi`) |
| Payment (v2) | `GET /checkouts/{cartId}/payment` (`getPayments`), `PUT /checkouts/{cartId}/payment/billing-address` (`setPaymentBillingAddress`), `POST /checkouts/{cartId}/payment/methods` (`addPaymentMethod`), `PUT/DELETE /checkouts/{cartId}/payment/methods/{methodId}` (`updatePaymentMethod`, `deletePaymentMethod`), `PUT /orders/{orderId}/payment` (`updateOrderPayment`) | `CheckoutsPaymentsController` (`implements PaymentApi`) |
| Order / Order Submission (deprecated v1 path — see below) | `POST /orders` (`submitOrder`) | `OrderController` (`implements OrderApi`) |
| Order Confirmation | `GET /{id}/order-confirmation` (`getOrderConfirmation`), `GET /orders/{orderReferenceId}` (`getOrderConfirmationDetails`) | `OrderController` |
| Promotion (v2) | `POST /checkouts/{cartId}/promotions` (`applyPromotionToCheckout`), `DELETE /checkouts/{cartId}/promotions/{promoCode}` (`deletePromoFromCheckout`) | `PromotionController` (`implements PromotionApi`) |
| Admin / Internal | `POST /internal/orders` (`invokeOrderAction` — resend/rebuild/rebuildAndSend to OMS), `POST /internal/enriched-email` (`resendEnrichedEmail`) — both defined in `admin_openapi.yaml` | `AdminController` (`implements AdminApi`) |

**Not found as first-class endpoints:** save-for-later / save-to-list, buy-again, account lists, BOPIW/ship-to-warehouse fulfillment selection, Affirm, myHealthmyData events, abandoned-cart event. See Known Gaps below.

---

## Known Gaps / Not Yet Implemented

> Use these as starting citations for a Feature's Modernization Status — always re-check the specific line/file directly before asserting status, since this snapshot ages.

| Area | File | Finding |
|------|------|---------|
| Ship-to-warehouse / BOPIW on order submission | `src/main/java/com/costco/basket/cart/oms/order/detail/OMSOrderDetailBuilderStandard.java:51-53` | For the **standard** (parcel-shipped) order path, `orderDetail.setPickWarehouseNo(0)` and `orderDetail.setShipToWarehouse(0)` are hardcoded to `0` with the comment "Some of these order detail values are hardcoded until more data becomes available to us." No BOPIW/ship-to-warehouse value is ever set. The OpenAPI contract also has no `FulfillmentType` enum exposing a warehouse-pickup option (`openapi.yaml:3014-3021`, `ShippingMode` schema only has `code`/`sequence`). This is in-scope (BOPIW) and appears **not implemented** for smallpack. |
| Ship-to-multiple-addresses validation | `src/main/java/com/costco/basket/cart/workflow/activities/order/checkout/OrderCheckoutCommonActivity.java:161-172` | `validateFulfillmentAddressesV2(...)` — the per-item fulfillment-address validation used for multi-address checkout — only runs `if (featureFlagService.isV2Enabled())`. `costco.features.v2` defaults to `false` everywhere except local dev (see Feature Flag section below), so this validation path is effectively inactive outside local. |
| Preferred Arrival Date (PAD) fulfillment options | `src/main/java/com/costco/basket/cart/service/FeatureFlagService.java:23-24,32,37` and `src/main/resources/application.yml:134-135` | Gated by `costco.features.include-pad-fulfillment-options`, default `false` in `application.yml`. Referenced in `FetchStandardItemsActivity.java` and surfaced via `CartItemResponseFulfillmentDtoMapper.java`. PAD is explicitly in-scope ("preferred arrival date") and is off by default. |
| Fraud "challenge" mode | `src/main/java/com/costco/basket/cart/service/FraudService.java:150-151` | `log.error("The fraud risk mode of challenge is not implemented"); throw new ActivityFailedException(...)`. Current config (`application.yml:160`) sets `fraud-risk-mode: MONITOR`; the `challenge` mode (likely used for ThreatMetrix-driven step-up/3DS challenge flows) throws if selected. |
| Hardcoded OMS order-detail values | `src/main/java/com/costco/basket/cart/oms/order/detail/OMSOrderDetailBuilderStandard.java:51` | Broader TODO: "Some of these order detail values are hardcoded until more data becomes available to us" — beyond warehouse/pickup, other fields in this builder may be placeholders; worth re-verifying per-field before citing as Complete. |
| Membership auto-renew workaround | `src/main/java/com/costco/basket/cart/oms/order/detail/configxml/OMSOrderDetailConfigXMLBuilderMembership.java:520` and `src/main/java/com/costco/basket/cart/oms/order/header/OMSOrderHeaderBuilderMembership.java:37` | Both flagged "TODO: ALERT ALERT this is a hacky and temporary workaround to support upgrade and renew of unverified [membership]" — membership-purchase-in-cart flow, not standard-cart smallpack, but worth flagging if membership-add-to-cart stories are authored from this repo. |
| Business membership price activities | `.../workflow/activities/price/item/membership/{RenewBusinessRegularMembershipPriceActivity,NewBusinessExecutiveMembershipPriceActivity,RenewBusinessExecutiveMembershipPriceActivity,NewBusinessRegularMembershipPriceActivity}.java` (class-level Javadoc) | Each is explicitly commented "Here to satisfy the business related price activities that are not implemented yet." Out of scope for BC (business consumer, standard cart) since these are business-*membership* pricing stubs, but confirms membership-pricing coverage is incomplete for some segments. |
| UCC eligibility check | `src/main/java/com/costco/basket/cart/workflow/activities/add/item/standard/UccEligibleActivity.java:27` | `// TODO: Pending implementation of UCC eligibility in product service, default to true.` — item-level UCC eligibility currently always evaluates true pending the upstream product-service capability. |
| Stale/mock external dependency | `src/main/resources/application.yml:498` | `# TODO; remove this mockserver config once the real endpoint is available` — an unnamed downstream integration is still pointed at a mock server config in at least one environment profile; re-check which integration before relying on it. |
| Abandoned cart event | Not found. Searched `src/main` for pub/sub topic wiring (`PubSubProperties.java:35-53`) and the `ABANDONED` cart status (`src/main/java/com/costco/basket/cart/model/CartStatus.java`) — the status enum value exists, but no producer/topic publishes an "abandoned cart" event anywhere in this repo. | In-scope "abandoned cart event" — **not found**, likely lives in a different service or is genuinely not yet built. |
| "myHealthmyData" events | Not found anywhere in `src/main` (no matches for `myhealthmydata`, `health-data`, or similar across cart/checkout/order-confirmation workflows or pubsub config). | In-scope requirement calls this out explicitly as possibly health-data/compliance-flagged. **No trace of it in this repo** — flag for human confirmation: does it live in a separate service, or is it simply not yet built? |
| Save for later / save-to-list / buy-again / account lists | Not found. No entity, repository, controller, or adapter references any saved-item, wishlist, or buy-again concept (`grep` across `src/main` for `savedItem`, `wishlist`, `buyAgain`, `accountList` found nothing relevant — the one `savedItem` hit in `CartService.java:237` is a local variable name unrelated to a "save for later" feature). | Genuinely appears **not started** in this repo. This may live entirely in an Identity/Account-managed-lists service outside this repo's scope — needs human confirmation of which service owns it. |
| Guest cart → member cart merge on login | Not found as an explicit "merge" operation. `OwnerActivity.java` (`src/main/java/com/costco/basket/cart/workflow/activities/owner/OwnerActivity.java`) tags a cart with owner/membership data via `OwnerService.initCartOwnerData(...)`, but there is no code path that combines two existing carts' items. | Ambiguous — could mean cart identity is owner-key-based so no merge is structurally needed, or that guest→member merge is unimplemented. Flag for human/architect confirmation. |
| Affirm (BNPL) | Not found anywhere in `openapi.yaml` `PaymentType`/`PaymentOption` enums (`openapi.yaml:2823-2861`) or in `workflow/activities/payments/`. | In-scope payment method **not implemented**. |
| Distinct "Costco Wallet" payment type | `openapi.yaml:2823-2861` (`PaymentOption`, `PaymentType` enums) | Only `DIGITAL_WALLET` exists as a generic wallet type (example payload uses a generic `walletId`, `openapi.yaml:2776-2786`); no separate `COSTCO_WALLET` type. Ambiguous whether "Costco Wallet" and "Digital Wallet" are the same concept in this system or Costco Wallet is a distinct unimplemented capability — flag for human confirmation. |

### Feature-Flagged Off by Default

> Capabilities that exist in code but are not yet live — treat as **Partial**, not Complete.

| Flag Name | Affected Capability | Notes |
|-----------|---------------------|-------|
| `costco.features.v2` (bound in `FeatureFlagService.java:15,29`) | The entire v2 checkout code path, including multi-address fulfillment validation (`OrderCheckoutCommonActivity.java:162`) and a payment-method adjustment step in add-to-cart (`AddToCartWorkflow.java:92-99`) | Default `false` (`@Value("${costco.features.v2:false}")`). Only `application-local.yml:62` sets it `true`. Not set in `application.yml`, `application-tst.yml`, `application-sbx.yml`, or `application-prd.yml` — i.e. **off in every real environment profile found in this repo.** The `/checkouts/**` v2 endpoints exist and are routable, but this flag gates specific v2-only validation/adjustment behavior inside them; re-verify per capability before calling any v2-flagged behavior "Complete." |
| `costco.features.include-pad-fulfillment-options` | Preferred Arrival Date (PAD) fulfillment option | Default `false` (`application.yml:135`). |
| `costco.features.sites.usbc.save-the-sale-enabled` | "Save the sale" (recover a cart/order after a submission failure) | `false` for `usbc` (Business Consumer/costco.com — the in-scope site) in `application.yml:142`. |
| `costco.features.sites.usbc.save-the-sale-on-order-publish-failure-enabled` | Save-the-sale specifically on OMS publish failure | `false` for `usbc` in `application.yml:144`. |
| `costco.features.sites.usbc.member-only-checkout` | Membership-required gating at checkout | `false` for `usbc` in `application.yml:140` (it is `true` for the `cabc` — Canada Business Consumer — site, `application.yml:150`). |
| `costco.features.sites.usbc.tax-calculated-enabled` | Real-time tax calculation at checkout | `false` for `usbc` in `application.yml:141`. |
| `costco.features.sites.usbc.apple-pay-enabled` / `apple-pay-employee-only` | Apple Pay as a digital-wallet payment option | Both `false` for `usbc` in `application.yml:145-146`. |
| `costco.features.sites.usbc.payments-hub-membership-number-enabled` | Membership-number handling via the newer Payments Hub adapter | `false` for `usbc` in `application.yml:147`. |
| `costco.security.authentication-enabled` | JWT signature verification on all inbound requests | Defaults `true`; documented as disable-only-for-perf-testing (`SecurityConfig.java:18-24,41-48`). Not a product-capability flag, but material for any security/compliance review of this repo. |

### Deprecated But Still Running

> Endpoints or code paths that are deprecated but still active during a migration period.

| Item | Deprecation Note |
|------|-----------------|
| `POST /membership/items` (`addItemToMembershipCartDeprecated`) | Explicitly marked `deprecated: true` in the OpenAPI spec (`openapi.yaml:294`) with summary "Deprecated - add item to membership cart." |
| `GET /{id}/order-confirmation` (`getOrderConfirmation`) | Marked `deprecated: true` at `openapi.yaml:459`; superseded by `GET /orders/{orderReferenceId}` (`getOrderConfirmationDetails`). |
| `POST /membership/order` (`placeOrderForMembershipCart`) and `POST /orders` (`submitOrder`) | Not marked `deprecated` in the OpenAPI spec itself, but `RequestContext.java:18,112` carries the comment "TODO remove `/membership/order/**` & `/orders/**` from PATH_MATCHER once we fully deprecate those APIs" — these are the pre-v2 checkout submission paths being phased out in favor of the `/checkouts/{cartId}/...` v2 flow (see `costco.features.v2` above). |
| Several response-schema fields | `openapi.yaml` marks individual schema fields `deprecated: true` at lines 2009, 2013, 2016, 2031, 2054, 2063, 2587, 2697, 2954-2955 ("deprecated: use details"), 3000, 3121-3122 ("deprecated in favor of more generic PriceDetail object"), 3401, 3404, 3407 — re-check the surrounding schema before building a Feature against any of these fields. |
| Old vs. new payment-processing activities | `workflow/activities/payments/{click2pay,creditcard,digitalwallet,shopcard,giftofmembership}/Old*Activity.java` (e.g. `OldProcessCreditCardActivity.java`, `OldProcessClick2PayActivity.java`, `OldProcessDigitalWalletActivity.java`, `OldProcessShopCardActivity.java`, `OldProcessGiftOfMembershipActivity.java`) exist alongside non-`Old`-prefixed replacements in the same packages — a live old/new pair per payment type, consistent with the same v1→v2 migration. |
| Deprecated DB columns | `liquibase/spanner/changelogs/0016_drop_unused_deprecated_columns.sql`, `0019_drop_unused_deprecated_columns.sql`, `0026_remove_deprecated_column_constraints.sql` (and BigQuery equivalents `0016`, mirrored) show an active, ongoing cleanup of previously-deprecated columns (e.g. legacy `cart.order_number`, per `admin_openapi.yaml:75-78`, replaced by `cart.order_id`). |

---

## Capabilities That Appear Fully Built

> List capabilities confirmed Complete for contrast with the gaps above.

- **Cart item add/view/update-quantity/remove** — `GET/POST /cart/items` and `GET/POST /carts/{cartId}/items`, `PATCH /carts/{cartId}/items/{itemId}` (`openapi.yaml:104-162,1225-1342`), backed by `CartItemsController implements CartItemsApi` and `AddToCartWorkflow`, `UpdateCartItemWorkflow`, `DeleteCartItemsWorkflow`.
- **Cart summary/totals** — `GET /cart/summary`, `GET /carts/{cartId}/summary`, `GET /checkouts/summary` (`openapi.yaml:475-536,614-639`), backed by `CalculatePriceWorkflow.java` and `mapper/cart/summary/`, `mapper/checkout/summary/CheckoutSummaryMapper.java`.
- **Shipping address (single) get/set at checkout** — `GET/PUT /checkouts/{cartId}/shipping-address` (`openapi.yaml:894-964`), `CheckoutController`, `CartAddressService.java`.
- **Fulfillment record CRUD (add/get/delete fulfillment, get/set fulfillment address, get/set/delete gift message)** — `POST/GET/DELETE /checkouts/{cartId}/fulfillments[/{fulfillmentId}][/address|/gift-message]` (`openapi.yaml:965-1224`), `FulfillmentController implements FulfillmentApi`.
- **Payment method add/update/delete for Shop Card, Credit Card, Click2Pay, Digital Wallet, Gift of Membership** — `POST/PUT/DELETE /checkouts/{cartId}/payment/methods[/{methodId}]` (`openapi.yaml:1493-1605`), `PaymentType` enum (`openapi.yaml:2854-2861`), and dedicated activity packages per method under `workflow/activities/payments/{shopcard,creditcard,click2pay,digitalwallet,giftofmembership}/`.
- **FSA-card eligibility flagging** — `containsFsaItems` / `containsNonFsaItems` cart flags (`openapi.yaml:3802-3807`) and `FSA_CARD_NOT_ELIGIBLE` error code (`openapi.yaml:2259`).
- **ThreatMetrix fraud/device signal capture** — `service/FraudService.java`, `mapper/ThreatMetrixMapper.java`, `model/ThreatMetrixLoggingData.java`, `libs.threatmetrix.adapter` (`build.gradle:95`).
- **Promo code apply/remove at checkout** — `POST /checkouts/{cartId}/promotions`, `DELETE /checkouts/{cartId}/promotions/{promoCode}` (`openapi.yaml:1606-1653`), `PromotionController`, `workflow/activities/payments/promotions/RedeemPromoActivity.java`.
- **Alcohol age-restriction consent capture** — `PATCH /checkouts/{cartId}/terms-acknowledgement` (`openapi.yaml:777-893`), `rules/activity/restrictions/AlcoholAgeRestrictionRule.java`, `workflow/activities/restrictions/ValidateCartAlcoholAgeRestrictionsActivity.java`, `workflow/activities/cart/terms/UpdateCartAlcoholAgeRestrictionsActivity.java`, gated by `costco.features.sites.*.alcohol-age-restriction-enabled` (`true` for `usbc` in `application.yml:143`).
- **Order submission orchestration** — `SubmitOrderWorkflow.java` chains auth-attempt check → checkout validation → member-only-checkout validation → product-data refresh → funds confirmation → cart persistence → OMS order build/save → order publish → order-status-email enrichment → order-number retrieval → payment-method adjustment (`SubmitOrderWorkflow.java:90-415`). Contract-level evidence of inventory check, shipping-restriction check, and stale-cart/price-changed handling: `POST /orders` 400 response documents `INSUFFICIENT_FUNDS, PRICE_TOTAL_CHANGED, ITEM_OUT_OF_STOCK, ITEM_SHIP_RESTRICTED, MEMBERSHIP_REQUIRED, MEMBERSHIP_EXPIRED, MEMBERSHIP_CANCELLED, MEMBERSHIP_INVALID, CART_NOT_FOUND, CART_ALREADY_SUBMITTED` (`openapi.yaml:441-442`).
- **Order confirmation email (event-driven)** — `workflow/activities/order/publish/PublishOrderStatusEmailEnrichedActivity.java`, Pub/Sub producer `orderStatusEmailEnrichedProducer` (`PubSubProperties.java:37`), and an admin resend endpoint `POST /internal/enriched-email` (`admin_openapi.yaml:49-65`, `AdminController`).
- **Order confirmation retrieval** — `GET /orders/{orderReferenceId}` (`getOrderConfirmationDetails`, `openapi.yaml:537-560`), `OrderController`.
- **Retail delivery fee / development fee / non-member surcharge / executive-member rewards calculation** — dedicated activities `workflow/activities/price/RetailDeliveryFeeReconciliationActivity.java`, `workflow/activities/fulfillment/fee/DeliveryFeeEligibilityActivity.java`, `workflow/activities/add/item/standard/CalculateMembershipSurchargeActivity.java` (non-member surcharge + development fee), `workflow/activities/add/item/standard/CalculateExecutiveRewardsActivity.java` / `rules/activity/cart/total/standard/CalculateExecutiveRewardsRule.java`; all four values surfaced in `CheckoutSummaryMapper.java` and persisted on `CartEntity`/`CartItemEntity`.
- **Membership number edit at checkout** — `PUT /checkouts/{cartId}/membership/number` (`updateMembershipNumber`, `openapi.yaml:640-669`).
- **Cart terms acknowledgement persistence** — `entity/CartTermsAcknowledgmentEntity.java`, liquibase `0027_add_cart_terms_ack.sql` (both spanner and bigquery trees).

---

## How to Use This Doc for a Feature's Modernization Status

1. Find the legacy component's domain in `LegacyTechStack-Analysis.md`.
2. Find the matching endpoint or section above.
3. Open the cited file(s) directly and confirm current behaviour — this doc is a snapshot, not a live truth source.
4. Classify as **Complete** (implemented, no open TODO/flag-off at that spot), **Partial** (exists but flag-gated, stubbed, or has a documented known limitation), or **Not started** (nothing found after checking).
5. If the legacy behaviour also has a UI component, cross-reference `FrontendModTechStack-Analysis.md` before writing the Feature's Modernization Status — a capability can be Complete on one side and Partial/Not-started on the other.
6. Write the Modernization Status line in the Feature's Background per the feature guide (§6), citing the specific file(s)/endpoint(s) — never assert status without a citation.
