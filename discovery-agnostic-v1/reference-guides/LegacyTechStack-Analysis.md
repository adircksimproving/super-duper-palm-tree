# Legacy System — Tech Stack Analysis

> **When to use this file:** Only if a legacy codebase was confirmed as available during the onboarding interview (`README.md` Section 5). If no legacy codebase exists for this project, this file does not apply — skip it entirely and work from the PM artifact or other confirmed source of truth.
>
> **Purpose:** This document maps the business domains and views of the legacy system to where their logic lives, so an agent can quickly locate the right source files before researching requirements. Populate this document at the start of each project before authoring any Features or User Stories.
>
> **Project setup:** Replace every `[PLACEHOLDER]` section below with analysis of your actual legacy codebase. The structure is a template — add, remove, or rename sections to match your system.

---

## Overview

**Platform:** IBM WebSphere Commerce (WCS) 7.x Feature Pack, extended with custom Costco storefront code (`com.costco.commerce.*`), plus two small satellite Spring Boot 2.x services (`CostcoWebApp`, `CostcoCommons`) for utility functions.
**Architecture pattern:** MVC monolith on WCS — Struts 1 action/controller layer → WebSphere Commerce "Controller/Task Command" pattern (Command design pattern, EJB-backed) → JSP/JSPF "widget" views assembled via Struts Tiles. Order/inventory/payment integrations are extended out to external systems via REST/SOAP web services and IBM WebSphere Message Broker (WMB) / MQSeries (WMQ) message flows.
**Primary language/runtime:** Java 8, deployed to IBM WebSphere Application Server (WAS) as EJB/servlet modules (`WebSphereCommerceServerExtensionsLogic`, `WebSphereCommerceServerExtensionsData`, `Stores`).
**Legacy codebase location:** `/Users/austin.dircks/Desktop/discovery-copilot/ecommerce-web` (git repo, external reference — not part of this workspace).
**Modernization goal:** Migrate `journey.standardCart.bc.smallpack` (Business Consumer / costco.com standard-cart, small-package fulfillment: cart, checkout, order confirmation, and the supporting membership/payment/fraud/fulfillment rules) off this WebSphere Commerce monolith onto Universal Cart & Checkout (UCC).

**Scope note:** This analysis covers only the business areas listed in the project brief (cart, checkout, payment, order confirmation, membership gating, cart merge, alcohol/FSA/gift-card/warranty/backorder add-ons, etc.) for the US Business Consumer (BC) site. It intentionally does not map: `CommerceSearch` (search/Solr/Lucidworks), `CostcoFeed`/`CostcoFeedMonitoring`/`CostcoFeedWeb` (catalog/item feed processing), B2B-specific requisition-list/quick-order/PO flows (`WebCommerce/Stores/WebContent/CostcoGLOBALSAS/ShoppingArea/OrderCreationSection`), `ManagementCenter`/`SiteAdministration`/`OrganizationAdministration*` (back-office tooling), or `CostcoPharmacyExtensionsLogic` (pharmacy-specific), except where a file is shared/common code also used by the in-scope cart/checkout flow (called out explicitly below).

---

## Core Platform

| Component | Details |
|-----------|---------|
| Language version | Java 8 (`org.eclipse.jdt.core.compiler.compliance=1.8`, confirmed in `WebCommerce/WebSphereCommerceServerExtensionsLogic/.settings/org.eclipse.jdt.core.prefs`) |
| Primary framework | IBM WebSphere Commerce 7.x Feature Pack extensions (Struts 1 + WCS Command framework: `ControllerCommand`/`TaskCommand`, EJB 2.x entity/session beans). Satellite services `CostcoWebApp` and `CostcoCommons` run Spring Boot 2.4.3 / 2.0.4.RELEASE respectively (`CostcoWebApp/CostcoWeb/pom.xml`, `CostcoCommons/pom.xml`) but are **not** part of the cart/checkout request path — `CostcoWebApp`'s controllers are `BarcodeController`, `HeartbeatController`, `ResetCounterController`, `UserController` (`CostcoWebApp/CostcoWeb/src/main/java/com/costco/spring/controller/`), i.e. unrelated utility endpoints. |
| Application server | IBM WebSphere Application Server (WAS), fronted by IBM HTTP Server (`Infrastructure/IHS`, `Infrastructure/IHS.bc`, `Infrastructure/IHS.bd`) |
| Database | IBM DB2 (`WebCommerce/WebSphereCommerceServerExtensionsData/ejbModule/META-INF/backends/DB2UDBNT_V95_2/ewasdbsv.dbm`) is the core commerce database backing cart/order/member entities. (SQL Server (`sqljdbc4`) and DB2 JDBC jars also appear in the unrelated `CostcoWebApp`/`CostcoCommons` satellite services' `pom.xml`, used for those services' own data needs, not cart/checkout.) |
| ORM / data access | EJB 2.x Entity Beans + WebSphere Commerce "Access Beans" (e.g., `OrderAccessBean`, `OrderItemAccessBean`) generated from EJB deployment descriptors under `WebCommerce/WebSphereCommerceServerExtensionsData/ejbModule/`; business logic reads/writes through these Access Beans rather than a modern ORM (no JPA/Hibernate in the cart/checkout path). |

---

## Frontend Technologies

| Component | Details |
|-----------|---------|
| Rendering | Server-side JSP/JSPF "widgets" assembled into pages via Struts Tiles definitions (e.g., `WebCommerce/Stores/WebContent/WEB-INF/tiles-defs-checkout.xml`). Two generations of markup coexist: an older widget set under `.../CostcoGLOBALSAS/ShoppingArea/CheckoutSection` and `.../ShopcartSection`, and the current "Redesign v2" widget set under `.../CostcoGLOBALSAS/Redesign/v2/Body/Cart`, `.../Redesign/v2/Body/Checkout`, and `.../Redesign/v2/Widgets/Checkout/Sections/*` — the tiles definitions (`tiles-defs-checkout.xml`) point the live `cart` and `singlePageCheckout` tile bodies at the Redesign/v2 JSPs, confirming Redesign/v2 is the active production markup for cart and checkout today. |
| JavaScript framework | Primarily jQuery + hand-rolled modules (webpack 1.x, Babel ES2015 preset — see `WebCommerce/Stores/WebContent/RWDStaticAssets/package.json`), with incremental React "islands" for isolated widgets (e.g., CostcoPay account details, price adjustment) under `WebCommerce/Stores/WebContent/RWDStaticAssets/react/` and `.../react-variant/`, rendered into JSP host pages via `.../CostcoGLOBALSAS/React/*.jsp` and `ReactUtil.jspf`. No SPA framework drives the overall cart/checkout flow — it is still page/tile-based MVC with AJAX calls into WCS controller commands. |
| Asset delivery | Static CSS/SCSS/JS bundled by webpack from `WebCommerce/Stores/WebContent/RWDStaticAssets/` (scss, js, fonts, img) and served alongside the JSP-rendered pages (no separate CDN pipeline visible in-repo). |
| Key UI patterns | Page-per-step MVC with AJAX-driven in-page updates. Cart and checkout client logic lives in `RWDStaticAssets/js/cart/cart.js` and `RWDStaticAssets/js/checkout/*.js` (e.g., `checkout.js`, `checkout_helper.js`, `creditcard.js`, `costcoWallet.js`, `fraud.js`, `eddservice.js`, `ordersummary.js`, `accertify.threeds.js`, `applepay.js`). |

---

## Key Business Modules

### In-Scope Domains

| Domain | Location | Key File Types | Notes |
|--------|----------|---------------|-------|
| Cart display / add-to-cart / item list / qty-remove | `WebCommerce/WebSphereCommerceServerExtensionsLogic/src/com/costco/commerce/order/commands/` (`CostcoAddToCartCmd(Impl)`, `AjaxAddMultipleItemsToCartCmd(Impl)`, `ManageShoppingCartCmd(Impl)`, `AjaxModularManageShoppingCartCmd(Impl)`, `AjaxQuantityCmdImpl` under `member/commands/`); views in `WebCommerce/Stores/WebContent/CostcoGLOBALSAS/Redesign/v2/Body/Cart/CartBody.jsp` and `.../Redesign/v2/Widgets/ItemLine/` | `*Cmd.java`, `*CmdImpl.java`, `*.jsp`, `*.jspf` | Older cart view still wired: `.../CostcoGLOBALSAS/ShoppingArea/ShopcartSection/ShopCartDisplay.jsp`, `OrderItemDisplay.jsp` |
| Save-for-later / save-to-list | `.../src/com/costco/commerce/saveforlater/commands/` (`AjaxSaveForLaterCmd(Impl)`, `SFLMoveToCartActionCmd(Impl)`, `SFLRemoveActionCmd(Impl)`, `SFLSaveActionCmd(Impl)`, `MigrateSFLItemsCmd(Impl)`), `.../shoppinglist/` (wish list / "buy again" style lists), `member/commands/AjaxGetShoppingListCmd(Impl)`; views `.../Redesign/v2/Widgets/Cart/SaveForLater/SaveForLaterItems.jsp` | `*Cmd.java`, `*CmdImpl.java`, `*.pojo`, `*.jsp` | "SFL" = Save For Later |
| Cart summary / shipping method / EDD / BOPIW | `.../src/com/costco/commerce/order/commands/` (`CostcoSelectShippingCmd(Impl)`, `AjaxWarehouseUpdateCmd(Impl)`, `AjaxPickUpWarehouseUpdateCmd(Impl)`, `SetWarehouseNumberCmd(Impl)`, `ManageDeliveryOptionsCmd`), `.../warehousedelivery/commands/` (`GetPickUpAvailabilityFromOMSTaskCmd(Impl)`, `ReservedBopiItemsFromOMSTaskCmd(Impl)`, `AjaxDeliveryWarehouseLocatorCmd(Impl)`); EDD widget `.../CostcoGLOBALSAS/Widgets/EstimatedDeliveryDate/` (with Narvar variant); BOPIW views `.../Redesign/v2/Widgets/Item/WarehousePickup/OrderLineBopiwPickupSelector.jsp` | `*Cmd.java`, `*CmdImpl.java`, `*.jsp`, `*.jspf` | BOPIW = Buy Online Pickup In Warehouse |
| Checkout — shipping address / multi-address | `.../src/com/costco/commerce/checkout/singlepage/` (`SinglePageCheckoutViewCmd(Impl)`, `AjaxSubmitShippingAddressStepCmd(Impl)`, `steps/ShippingAddressStep.java`, `steps/ShippingOptionsStep.java`), `order/commands/CostcoMultiShippingCmd(Impl)`, `CostcoMultiShippingImprovementsCmdImpl`; views `.../Redesign/v2/Widgets/Checkout/Sections/ShippingAddress/`, `.../ShippingOptions/`, `.../Widgets/Checkout/MultiAddressShipping/MultiAddressShippingDisplay.jsp` | `*Cmd.java`, `*CmdImpl.java`, `steps/*.java`, `*.jsp` | |
| Checkout — payment methods (Shop Card, Wallet, credit/debit, Click2Pay, Affirm) | `.../src/com/costco/commerce/payment/commands/` (`CreditCardProcessCmd(Impl)`, `CashCardProcessCmd(Impl)`, `ACHCaptureProcessCmdImpl`, `ApplePayProcessCmdImpl`), `.../payment/wallet/commands/` (`AjaxOpenEnterpriseWalletRestCmd(Impl)`, `WalletCheckoutCallbackCmd(Impl)`), `.../costcopay/payment/commands/` (`CostcoPayAddPaymentWSCmd(Impl)`, `CostcoPayGetPaymentWSCmd(Impl)`), `.../digitalwallet/payment/commands/` (`ProcessDigitalShopCardTaskCmd(Impl)`, `TransferShopCardFundsToWalletCmd(Impl)`); views `.../Redesign/v2/Widgets/Checkout/Sections/PaymentMethod/` (subfolders: `CreditCard/`, `CashCardV2/ShopCardModular.jsp`, `DigitalWallet/DigitalShopCard.jsp`, `ClickToPay/`, `AffirmPay/AffirmPay.jsp`, `ApplePay/`, `ACH/`) | `*Cmd.java`, `*CmdImpl.java`, `*.jsp`, `*.jspf` | |
| Checkout — fraud check (ThreatMetrix) / 3DS | `.../src/com/costco/commerce/threatmetrix/integration/model/` (`ThreatMetrixRequest.java`, `ThreatMetrixResponse.java`, `OrderDetail.java`); views `.../Widgets/Fraud/FraudCheckoutFingerprint.jspf`, `.../Redesign/v2/Widgets/Checkout/Sections/PaymentMethod/UI/ThreatMetrix.jspf` and `LexiNexisThreatMetrix.jspf`; 3DS: `.../Widgets/Checkout/Payment/ThreedsChallengeHandler.jsp`, `.../Widgets/OrderDetails/SubmitPayment/ThreeDsAuthenticateView.jsp`, `api/CostcoEditPaymentThreeDSResponseModifier.java`; client JS `RWDStaticAssets/js/checkout/fraud.js`, `accertify.threeds.js` | `*.java`, `*.jsp`, `*.jspf`, `*.js` | Accertify also referenced (`Widgets/Checkout/Payment/Accertify.jspf`) alongside ThreatMetrix — flag for human confirmation on which fraud provider is currently authoritative vs. legacy/parallel |
| Checkout — CyberSource / payment gateway | `.../src/com/costco/commerce/cybersource/payment/constants/CyberSourceConstants.java`; also referenced from `member/payment/commands/CybersourcePaymentTokenTaskCmdImpl.java` | `*.java` | CyberSource constants file is thin — most gateway call logic sits in `payment/commands/` and `member/payment/commands/`; full CyberSource client/service class was **not located** by name — flag for human confirmation |
| Checkout — billing address, order summary (promo, membership fees, retail delivery fee) | `.../src/com/costco/commerce/order/commands/` (`BillingPaymentCmd(Impl)`, `CostcoPostPromotionCodeAddRemoveCmd(Impl)`, `CostcoPromotionCodeAddRemoveControllerCmdImpl`, `ManageCORetailDeliveryFeeItemCmd(Impl)` [Colorado], `ManageMNRetailDeliveryFeeItemCmd(Impl)` [Minnesota], `LinkedFeesAddTaskCmd(Impl)`); views `.../Redesign/v2/Widgets/Checkout/OrderSummary/` (via `.../CostcoGLOBALSAS/Widgets/Checkout/OrderSummary/OrderSummary.jsp` and `RewardDiscount/RewardDiscount.jsp`) | `*Cmd.java`, `*CmdImpl.java`, `*.jsp` | Retail delivery fee logic is state-specific (separate CO and MN command classes) |
| Order submission (inventory check, fraud check, OMS submission) | `.../src/com/costco/commerce/order/commands/` (`CostcoCheckOutCmd(Impl)`, `CostcoCheckOrderAcceptanceCmdImpl`, `CostcoProcessOrderSubmitEventCmdImpl`, `CheckInventoryExtCmd(Impl)`, `CheckGroceryInventoryAvailabilityCmd(Impl)`, `SterlingOrderStatusTaskCmd(Impl)`), `.../fulfillment/commands/` (`GetInventoryBalanceCmd(Impl)`, `InventoryBalanceUpdateCmd(Impl)`), `.../order/omsinventory/vo/OMSInventoryRequestVO.java` | `*Cmd.java`, `*CmdImpl.java`, `*VO.java` | "Sterling" naming indicates OMS = IBM Sterling Order Management |
| Order confirmation page | `.../src/com/costco/commerce/order/commands/CostcoCheckOutCmdImpl.java` (submission), `email/commands/OrderConfirmationEmailCmd(Impl)`, `OrderConfirmationEmailListenerCmd(Impl)`; views `.../Redesign/v2/Body/Checkout/OrderConfirmation/OrderConfirmationBody.jsp`, `Confirm_Data.jsp` (older equivalents: `.../CostcoGLOBALSAS/ShoppingArea/CheckoutSection/OrderConfirmation.jsp`, `.../Widgets/Checkout/Confirm/ConfirmationBody.jsp`) | `*Cmd.java`, `*CmdImpl.java`, `*.jsp` | |
| Membership status interrupt / gating on cart | `.../src/com/costco/commerce/membership/commands/` (`GMPLookupMembershipControllerCmd(Impl)`, `GMPRetrieveMembershipCmd(Impl)`, `GMPManageMembershipTaskCmd(Impl)`), `api/MembershipStatusCmdResponseModifier.java`, `api/CostcoBCUSVerifyMembershipResponseModifier.java`; views `.../CostcoGLOBALSAS/Body/QuickMembershipCheckout/`, `.../Body/membershipvalidation/` | `*Cmd.java`, `*CmdImpl.java`, `*.jsp` | GMP = the internal Costco Global Membership Platform integration layer |
| Cart merge (guest → member) | `.../src/com/costco/commerce/order/commands/CostcoMergecartTaskCmd(Impl).java`, `CostcoGuestUserOrderResetCmdImpl.java`; contract merge counterpart `.../warehousecatalog/commands/CostcoMergeContractTaskCmdImpl.java`; also touched from `security/commands/LogonCmdImpl.java` (merge triggered on login) | `*Cmd.java`, `*CmdImpl.java` | |
| Abandoned cart events / order confirmation email | Order confirmation: `.../src/com/costco/commerce/email/commands/OrderConfirmationEmailCmd(Impl).java`, email templates `WebCommerce/Stores/WebContent/USBC/Emails/OrderReceived_en_US.txt`, `OrderShippedHTML_en_US.txt`, `OrderDeliveredHTML_en_US.txt`. Abandoned-cart triggers were **not located** as a dedicated command class — likely driven externally via the Adobe Journey Optimizer integration (`.../src/com/costco/commerce/adobe/` package, `AjoRequestKeys.java`) rather than in-app WCS code; flag for human confirmation | `*.java`, `*.txt` | |
| Alcohol age restriction / delivery attestation | `.../src/com/costco/commerce/order/commands/AjaxAgeRestrictionDeliveryTermsCheckCmd(Impl).java`; views `.../Widgets/Checkout/DeliveryOption/AlcoholTermsCond.jspf`, `.../Redesign/v2/Widgets/Checkout/Sections/ShippingAddress/AgeRestrictionDeliveryTerms.jspf` | `*Cmd.java`, `*CmdImpl.java`, `*.jspf` | |
| FSA card eligibility | `.../src/com/costco/commerce/datafeed/pt/commands/FSARangesFeedImportCmd.java` (feed of FSA-eligible item ranges); consuming logic referenced from `payment/util/PaymentHelper.java` and `payment/constants/PaymentConstants.java` | `*.java` | The feed-import command itself is out of the in-scope feed-processing area, but is the source of the FSA eligibility data used at checkout — included as a cross-reference |
| Digital gift card acknowledgement | Not located under an explicit "gift card acknowledgement" name. Related: Costco Shop Card handling in `digitalwallet/payment/commands/ProcessDigitalShopCardTaskCmd(Impl).java` and view `.../Redesign/v2/Widgets/Checkout/Sections/PaymentMethod/CashCardV2/ShopCardModular.jsp` / `GiftOfMbrshpModular.jsp` (gift-of-membership). Flag as **not clearly located** for a dedicated "acknowledge this is a gift card" interstitial — needs human confirmation |
| Warranty add-ons | `.../Redesign/v2/Widgets/ProtectionPlan/ProtectionPlan.jsp` (+ `_Data.jspf`, `_UI.jspf`); order-side references in `order/util/OrderHelper.java` and `order/util/OrderItemHelper.java` and `order/commands/CostcoAddToCartCmdImpl.java` | `*.jsp`, `*.jspf`, `*.java` | Referred to in-code as "Protection Plan" |
| Backorder / preorder | `.../Redesign/v2/Widgets/Notifications/BackOrderNotification/BackOrderNotification.jsp` (+ `_Data.jspf`, `_UI.jspf`) | `*.jsp`, `*.jspf` | Preorder-specific naming not found separately — likely handled by the same backorder flag/notification path; flag for confirmation |
| Right-to-repair clause | Referenced in `catalog/beans/CostcoCatalogEntryDataBean.java` and surfaced on PDP/cart line views: `.../Redesign/v2/Widgets/Product/ProductDetails.jsp`, `.../Redesign/v2/Widgets/ItemLine/CartOrderItem_UI.jspf`, `.../Redesign/v2/Widgets/ItemLine/ReviewItemLine.jsp` | `*.java`, `*.jsp`, `*.jspf` | Appears to be attribute/label-driven (catalog entry attribute) rather than a dedicated command class |
| High-value item flag | **Not located** under an explicit "high value item" name in the in-scope order/cart packages (one indirect hit in `catalog/nav/commands/CostcoCategoryDisplayCmdImpl.java`, which is catalog navigation, not cart/checkout). Flag for human confirmation — may be modeled as a generic catalog-entry attribute rather than a named business rule class |
| Member-only item flag | `.../src/com/costco/commerce/order/util/OrderItemHelper.java` (`isMemberOnlyItem(OrderItemAccessBean)`), `.../order/util/OrderHelper.java` (`hasMemberOnlyItems(Long orderId, CommandContext)`) — both reference `xcoab.getMemberShipReqd()` on the catalog entry | `*.java` | |
| Linked fees | `.../src/com/costco/commerce/order/commands/LinkedFeesAddTaskCmd(Impl).java`, `LinkedFeesAddBDTaskCmd.java`; view `.../CostcoGLOBALSAS/Widgets/Cart/Order/OrderDetailOrderSummary.jspf`, `.../Widgets/ItemLine/CartLinkedFeeItemLine.jsp`, `ReviewLinkedFeeItemLine.jsp` | `*Cmd.java`, `*CmdImpl.java`, `*.jsp` | |
| Free gift | `.../src/com/costco/commerce/order/commands/CostcoAddFreeGiftForDynamicKitCmdImpl.java` | `*.java` | |
| Item-level discounts | `.../CostcoGLOBALSAS/ShoppingArea/DiscountSection/` (view layer), `.../Widgets/Checkout/OrderSummary/RewardDiscount/RewardDiscount.jsp` (+ `_Data.jspf`, `_UI.jspf`); promotion engine command `order/commands/CostcoPromotionEngineOrderCalculateCmdImpl.java`, `CostcoManagePromotionCmd(Impl).java` | `*.jsp`, `*.jspf`, `*.java` | |
| Cobranded credit card marketing (Citi) | `.../src/com/costco/commerce/member/commands/CostcoCitiCreditApplicationCmd(Impl).java`, `.../member/citipayload/` package; credit-card helper `member/util/CreditCardHelper.java` | `*Cmd.java`, `*CmdImpl.java`, `*.java` | Citi issues the Costco Anywhere Visa cobranded card |
| ThreatMetrix / fraud fingerprinting (client) | `RWDStaticAssets/js/checkout/fraud.js`; server side under Integration & Messaging table below | `*.js` | |

### Supporting Utilities

| Helper / Utility | Purpose |
|-----------------|---------|
| `WebCommerce/WebSphereCommerceServerExtensionsLogic/src/com/costco/commerce/order/util/OrderHelper.java` | The central, very large (12,000+ line) helper for order/cart business rules — alcohol handling, member-only item checks, retail delivery fee logic, and many other cross-cutting order rules live here. Treat as the primary reference for "where is rule X enforced" questions about cart/order. |
| `.../order/util/OrderItemHelper.java` | Order-item-level rule helper (member-only item flag, warranty, FSA-adjacent logic) |
| `.../payment/util/PaymentHelper.java` | Payment business rules and FSA/tender-type helper logic |
| `.../payment/util/TokenSessionHelper.java` | Payment tokenization/session helper (cobrand/CyberSource token handling) |
| `.../member/util/MemberHelper.java` | Member profile/session helper used across checkout for logged-in member data |
| `.../member/util/CreditCardHelper.java` | Credit card validation/formatting helper, including cobranded card handling |
| `.../saveforlater/util/` (helper classes) | Save-for-later list manipulation helpers |
| `.../warehousedelivery/util/` (helper classes) | Warehouse/BOPIW location and delivery-window helpers |
| `.../util/bd/BusinessDeliveryHelper.java` | Shared delivery helper also used by Business Delivery (BD) flows — flagged here only because it is referenced from in-scope order code; the BD-specific flow itself is out of scope |
| `.../util/SQLQueryHelper.java` | Shared low-level SQL helper referenced from cart-merge and related order flows |

---

## Integration & Messaging

| System | Purpose | Integration Pattern |
|--------|---------|-------------------|
| CyberSource | Credit/debit card payment gateway, tokenization | REST/SOAP client via `payment/commands/CreditCardProcessCmd(Impl)`, `cybersource/payment/constants/CyberSourceConstants.java`, `member/payment/commands/CybersourcePaymentTokenTaskCmdImpl.java` |
| Costco Pay / Costco Wallet ("Enterprise Wallet") | Stored payment methods, Costco Shop Card balance/spend | REST calls via `payment/wallet/commands/AjaxOpenEnterpriseWalletRestCmd(Impl)`, `costcopay/payment/commands/CostcoPay*WSCmd(Impl)`, `digitalwallet/payment/commands/*` |
| SOK service (Shop Card / payment tender backend) | Add/remove/retrieve Shop Card and stored payments, submit payment | SOAP/REST client commands under `order/sok/commands/` (`SokAddShopCardCmd(Impl)`, `SokRemoveShopCardCmd(Impl)`, `SokRetrievePaymentsCmd(Impl)`, `SokSubmitPaymentCmd(Impl)`) — exact meaning of "SOK" acronym not confirmed in-repo; flag for human confirmation |
| Apple Pay | Digital wallet payment | Token-based integration via `checkout/applepay/token/` and `payment/commands/ApplePayProcessCmdImpl.java`; client `RWDStaticAssets/js/checkout/applepay.js` |
| Click2Pay | Network-tokenized card checkout | View integration only, under `.../Redesign/v2/Widgets/Checkout/Sections/PaymentMethod/ClickToPay/`; no dedicated server-side command package was located — likely handled inline within the payment step commands — flag for confirmation |
| Affirm | Buy-now-pay-later financing | View `.../Redesign/v2/Widgets/Checkout/Sections/PaymentMethod/AffirmPay/AffirmPay.jsp`; server-side integration command not separately named — likely folds into `payment/commands/` generically — flag for confirmation |
| ThreatMetrix (LexisNexis) | Fraud device fingerprinting/risk scoring at checkout | Client fingerprint widget `Widgets/Fraud/FraudCheckoutFingerprint.jspf` + `js/checkout/fraud.js`; server model classes `threatmetrix/integration/model/ThreatMetrixRequest.java` / `ThreatMetrixResponse.java` |
| Accertify | Referenced alongside ThreatMetrix in `Widgets/Checkout/Payment/Accertify.jspf` and `js/checkout/accertify.threeds.js` | Appears tied to 3DS challenge handling — relationship to ThreatMetrix (parallel vs. sequential fraud check) not fully confirmed — flag for human confirmation |
| 3-D Secure (3DS) | Card issuer authentication challenge | `Widgets/Checkout/Payment/ThreedsChallengeHandler.jsp`, `Widgets/OrderDetails/SubmitPayment/ThreeDsAuthenticateView.jsp`, `api/CostcoEditPaymentThreeDSResponseModifier.java` |
| Costco Global Membership Platform (GMP) | Membership lookup, status, add-on management | SOAP/REST client commands under `membership/commands/GMP*Cmd(Impl)` |
| IBM Sterling Order Management (OMS) | Order submission, order status, inventory | Naming convention `Sterling*` in `order/commands/SterlingOrderStatusCmd(Impl)`, `SterlingOrderStatusTaskCmd(Impl)`; inventory checks via `fulfillment/commands/GetInventoryBalanceCmd(Impl)`, `order/omsinventory/vo/OMSInventoryRequestVO.java`; message-based leg via WMB `OrderToOMS` flow (below) |
| WebSphere Message Broker (WMB) / MQSeries (WMQ) | Async order-to-OMS submission, inventory updates, OMS→email/status callbacks | Message flows under `WMB/Source/RCMessageFlowsForWebCommerce/OrderToOMS`, `.../InventoryUpdate`, `.../EmailFromOMS`, `.../ShipMethods`, backed by MQSeries queues in `WMQ/` |
| Adobe (Journey Optimizer / Analytics) | Likely abandoned-cart triggers, analytics tagging | `com/costco/commerce/adobe/` package (`AjoRequestKeys.java`, analytics commands), `Widgets/Checkout/Omniture/AnalyticsTags.jsp` |
| Narvar | Estimated delivery date (EDD) enrichment | `Widgets/EstimatedDeliveryDate/EstimatedDeliveryDate_Data_Narvar.jspf`, `_UI_Narvar.jspf` |

---

## Relevant Pages / Views

> Legacy view names below are taken directly from `WebCommerce/Stores/WebContent/WEB-INF/struts-config-costco-checkout.xml`, which maps Struts action paths to Tiles view names and JSP forward paths.

| Legacy View Name / Route | Human-Readable Name | Notes |
|--------------------------|---------------------|-------|
| `CheckoutCartDisplayView` (tile `cart` → `.../Redesign/v2/Body/Cart/CartBody.jsp`) | Cart Page | Older fallback JSP: `.../ShoppingArea/ShopcartSection/ShopCartDisplay.jsp` |
| `SinglePageCheckoutView` (tile `singlePageCheckout` → `.../Redesign/v2/Body/Checkout/Checkout.jsp`) | Checkout Page | Current single-page checkout |
| `MultiAddressPageCheckoutView` (tile `multiAddressPageCheckout` → `.../Redesign/v2/Body/Checkout/MultiAddress/MultiAddress_Data.jsp`) | Ship-to-Multiple-Addresses Checkout Page | |
| `CheckoutShippingView` / `CheckoutPaymentView` / `CheckoutReviewView` | Checkout — Shipping / Payment / Review steps | Legacy multi-step forwards (`shipping`, `payment`, `review` tiles) still wired alongside the single-page flow |
| `CheckoutConfirmationView` / `CheckoutConfirmationView_v2` | Order Confirmation Page | `_v2` forward maps to `confirmation_v2` tile; current body at `.../Redesign/v2/Body/Checkout/OrderConfirmation/OrderConfirmationBody.jsp` |
| `CheckoutDeliveryView` | Checkout — Delivery Options Page | `/ShoppingArea/CheckoutImprovementsSection/DeliveryOptionsDisplay.jsp` |
| `QuickMembershipCheckoutView` | Membership Interrupt / Quick-Join During Checkout | `.../CostcoGLOBALSAS/Body/QuickMembershipCheckout/` |
| `CheckoutIntermediateView` | Checkout Confirmation Intermediate/Loading Page | `.../CheckoutImprovementsSection/ConfirmationIntermediateDisplay.jsp` |
| `BillingPaymentDisplayView` | Billing & Payment Display (legacy) | `/ShoppingArea/CheckoutSection/BillingPaymentDisplay.jsp` |
| `CheckoutReviewDisplayView` | Order Review Page | |
| `LiveTicketCheckoutReviewView` | Live Tickets Checkout Review (out of scope, but shares the checkout review path) | Flag: LiveTickets is a distinct product type; excluded from analysis beyond this cross-reference |
| `ThreedsChallengeHandler` | 3DS Challenge Handler | `/Widgets/Checkout/Payment/ThreedsChallengeHandler.jsp` |
| `GetApplePayOrderInfo` | Apple Pay Order Info Endpoint | `/ShoppingArea/CheckoutSection/ApplePay/GetOrderInfoForApplePay.jsp` |
| `OrderConfirmationView` | Order Confirmation (alternate/legacy route) | |

---

## Where to Find Specific Business Logic

### Cart
- `WebCommerce/WebSphereCommerceServerExtensionsLogic/src/com/costco/commerce/order/commands/` — `CostcoAddToCartCmd(Impl)`, `ManageShoppingCartCmd(Impl)`, `AjaxModularManageShoppingCartCmd(Impl)`, `AjaxAddMultipleItemsToCartCmd(Impl)`
- `.../order/util/OrderHelper.java`, `.../order/util/OrderItemHelper.java`
- `WebCommerce/Stores/WebContent/CostcoGLOBALSAS/Redesign/v2/Body/Cart/`, `.../Redesign/v2/Widgets/Cart/`, `.../Redesign/v2/Widgets/ItemLine/`

### Save-for-Later / Shopping Lists
- `.../src/com/costco/commerce/saveforlater/commands/`
- `.../src/com/costco/commerce/shoppinglist/`
- `.../src/com/costco/commerce/member/commands/AjaxGetShoppingListCmd(Impl).java`

### Checkout / Shipping / Delivery
- `.../src/com/costco/commerce/checkout/singlepage/` (steps, commands, beans)
- `.../src/com/costco/commerce/order/commands/CostcoSelectShippingCmd(Impl).java`, `CostcoMultiShippingCmd(Impl).java`
- `.../src/com/costco/commerce/warehousedelivery/commands/`
- `WebCommerce/Stores/WebContent/CostcoGLOBALSAS/Redesign/v2/Widgets/Checkout/Sections/`

### Payment
- `.../src/com/costco/commerce/payment/commands/`, `.../payment/wallet/commands/`
- `.../src/com/costco/commerce/costcopay/payment/commands/`
- `.../src/com/costco/commerce/digitalwallet/payment/commands/`
- `.../src/com/costco/commerce/cybersource/payment/constants/CyberSourceConstants.java`
- `.../src/com/costco/commerce/threatmetrix/integration/model/`

### Order Submission / OMS / Inventory
- `.../src/com/costco/commerce/order/commands/CostcoCheckOutCmd(Impl).java`, `CostcoCheckOrderAcceptanceCmdImpl.java`, `CostcoProcessOrderSubmitEventCmdImpl.java`
- `.../src/com/costco/commerce/order/commands/SterlingOrderStatusCmd(Impl).java`, `SterlingOrderStatusTaskCmd(Impl).java`
- `.../src/com/costco/commerce/fulfillment/commands/`
- `WMB/Source/RCMessageFlowsForWebCommerce/OrderToOMS`, `.../EmailFromOMS`

### Membership / Cart Merge
- `.../src/com/costco/commerce/membership/commands/` (GMP integration)
- `.../src/com/costco/commerce/order/commands/CostcoMergecartTaskCmd(Impl).java`, `CostcoGuestUserOrderResetCmdImpl.java`
- `.../src/com/costco/commerce/security/commands/LogonCmdImpl.java` (merge trigger on login)

### Order Confirmation Email
- `.../src/com/costco/commerce/email/commands/OrderConfirmationEmailCmd(Impl).java`, `OrderConfirmationEmailListenerCmd(Impl).java`
- `WebCommerce/Stores/WebContent/USBC/Emails/OrderReceived_en_US.txt`, `OrderShippedHTML_en_US.txt`, `OrderDeliveredHTML_en_US.txt`

---

## Architecture Patterns

```
Legacy pattern (WebSphere Commerce Struts + Command framework):

HTTP Request
  → Struts ActionServlet (WEB-INF/struts-config-costco-checkout.xml maps path → ECActionForward)
  → WCS ControllerCommand (e.g., CostcoCheckOutCmdImpl implements CostcoCheckOutCmd)
      → delegates to one or more TaskCommands for sub-steps
        (e.g., CheckInventoryExtCmdImpl, CostcoCheckOrderAcceptanceCmdImpl,
         SterlingOrderStatusTaskCmdImpl, CostcoProcessOrderSubmitEventCmdImpl)
      → reads/writes EJB Entity/Access Beans (OrderAccessBean, OrderItemAccessBean) against DB2
      → for OMS submission, emits a message picked up by WebSphere Message Broker
        (WMB/Source/RCMessageFlowsForWebCommerce/OrderToOMS) onto an MQSeries queue (WMQ/)
        for asynchronous hand-off to IBM Sterling OMS
  → Struts Tiles definition resolves the forward's Tile name to a JSP body
    (WEB-INF/tiles-defs-checkout.xml: e.g., "CostcoGLOBALSAS.singlePageCheckout"
     → body = /CostcoGLOBALSAS/Redesign/v2/Body/Checkout/Checkout.jsp)
  → JSP/JSPF widgets render (e.g., Redesign/v2/Widgets/Checkout/Sections/PaymentMethod/PaymentMethod.jsp),
    each widget typically split into a "_Data.jspf" (data-gathering) and "_UI.jspf" (presentation) pair
  → Client-side AJAX (RWDStaticAssets/js/checkout/*.js) calls back into Ajax*Cmd controller
    commands (e.g., AjaxModularShippingCostsControllerCmd, AjaxOrderPromotionCmd) for in-page updates
    without a full page reload.

Concrete traced example — Add to Cart:
  RWDStaticAssets/js/cart/cart.js (client)
   → Ajax POST to a Struts action resolving to
     com.costco.commerce.order.commands.CostcoAddToCartCmdImpl
       (implements CostcoAddToCartCmd, extends WCS OrderItemAdd controller command)
   → CostcoAddToCartCmdImpl invokes CheckLimitOneItemCmdImpl, CheckInventoryExtCmdImpl,
     and order/util/OrderItemHelper.java rule checks (e.g., isMemberOnlyItem)
   → updates OrderItemAccessBean/OrderAccessBean (DB2)
   → response re-renders cart widgets (Redesign/v2/Widgets/ItemLine/CartOrderItem_UI.jspf)
     via the Cart page's "_Data"/"_UI" JSPF pair.

Modern extension pattern (for planning UCC target state — not present in legacy repo):
HTTP Request → API Gateway → Service (Cart/Checkout/Order) → Repository → Entity → JSON Response
```

---

## Codebase Statistics

> Counts scope-limited to the in-scope cart/checkout/order/payment/membership/fulfillment packages identified above — not the whole repository (whole repo spans catalog, search, feed processing, B2B, back-office tooling, etc., which are out of scope).

| Metric | Count |
|--------|-------|
| Total Java files across all `com.costco.commerce.*` packages (whole storefront logic module, for reference) | ~2,686 |
| Java files in in-scope packages (`order`, `orders`, `payment`, `checkout`, `costcopay`, `digitalwallet`, `saveforlater`, `shoppinglist`, `warehousedelivery`, `fulfillment`, `threatmetrix`, `cybersource`, `member`, `membership`, `inventory`) | ~902 |
| Controller/Task Command classes (`*Cmd.java` / `*CmdImpl.java`) within those in-scope packages | ~483 (`order/commands/` alone contains 140 files, i.e. ~70 command interface+impl pairs) |
| JSP/JSPF view files across the whole `CostcoGLOBALSAS` shared asset store (for reference) | ~1,935 |
| JSP/JSPF view files in the in-scope Redesign v2 Cart + Checkout folders (`Redesign/v2/Body/Cart`, `Redesign/v2/Body/Checkout`, `Redesign/v2/Widgets/Cart`, `Redesign/v2/Widgets/Checkout`) | ~101 |
| Database entities/models | Not independently counted — order/cart/member data is modeled as EJB Entity/Access Beans (e.g., `OrderAccessBean`, `OrderItemAccessBean`) generated under `WebCommerce/WebSphereCommerceServerExtensionsData/ejbModule/com/costco/commerce/`; no single "count" is meaningful without enumerating the EJB deployment descriptors, which was out of scope for this pass |

---

## Notes for Agents

- Only base requirements on **active, production code**. Do not write criteria from commented-out, dead, or non-production paths.
- Both an older widget generation (`.../CostcoGLOBALSAS/ShoppingArea/CheckoutSection`, `.../ShopcartSection`) and a current one (`.../CostcoGLOBALSAS/Redesign/v2/...`) exist side by side and are both still wired into `struts-config-costco-checkout.xml`/`tiles-defs-checkout.xml`. Treat **Redesign/v2** as the primary active flow (it is the tile target for the `cart` and `singlePageCheckout` definitions) and treat the older `ShoppingArea` JSPs as legacy/fallback unless a human confirms otherwise for a specific page.
- Items flagged "not located" or "flag for human confirmation" above (Click2Pay/Affirm server-side command ownership, Accertify vs. ThreatMetrix relationship, SOK acronym meaning, digital gift card acknowledgement, high-value item flag, preorder-vs-backorder distinction, exact CyberSource client class) should be confirmed with a human before being asserted as fact in a Feature or User Story.
- Do not modify the legacy codebase. It is reference only.
- If a file path above doesn't exist in the local `ecommerce-web` folder, flag it for the human rather than guessing at an alternative location.
