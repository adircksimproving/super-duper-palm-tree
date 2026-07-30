# Feature Parity — Feature Writing Reference Guide

> **Purpose:** This document is a reference for AI agents when generating Features for a feature parity or modernization initiative. Given a legacy component, code analysis output, or product brief, use this guide to produce correctly named and correctly scoped Features with well-structured descriptions and acceptance criteria ready for team refinement.
>
> **Scope:** This guide applies exclusively to the in-scope areas confirmed for this project. Do not generate Features for functionality outside those areas. Do not generate User Stories unless specifically requested.
>
> **Project setup:** Sections 2, 3, and 9 have been populated for Universal Cart & Checkout (UCC) — `journey.standardCart.bc.smallpack` — per `project-context.md`.

---

## 1. Source of Truth References

The sources available for this project are established during the onboarding interview in `README.md` Section 5. Apply only the rules that correspond to what was confirmed.

### If a legacy codebase is available
Use it as the primary source of truth for Feature requirements. Only write Features based on active, production code — not commented-out, dead, or non-production paths. Do not modify the legacy codebase; it is reference only.

### If no legacy codebase is available
Work from the PM artifact (PRD or Feature Brief), design files, or stakeholder documentation confirmed in the onboarding interview. Reference the specific source document in the Feature's Background field.

### If modernized repos are available (backend, frontend, or both)
Use `reference-guides/BackendModTechStack-Analysis.md` and/or `reference-guides/FrontendModTechStack-Analysis.md` to locate the relevant modern code, then determine whether the capability is already **Not started**, **Partial**, or **Complete**. A capability can be Complete on one side and Partial/Not-started on the other — check both if both repos exist. This status, with the specific file(s)/endpoint(s) that support it, is required in the Feature's Background (§6). Do not modify these repos; they are reference only.

### If no modernized repos are available
Omit the "Modernization Status" field from Feature descriptions, or replace it with: "No modernized repo available — net-new implementation."

---

## 2. Backlog Context

### Work Item Hierarchy

```
Theme
 └── Epic          (business capability / vertical)
      └── Feature  (UI component or functional area, scoped to a single view)
           └── User Story  (single implementable unit of work for one discipline)
                └── Task    (optional developer sub-task)
```

Features always live under an Epic. A Feature represents one UI component or functional area within a single view — not an entire page or flow.

### Active Epics (Verticals)

| Epic | Vertical Key | Status | Notes |
|------|-------------|--------|-------|
| `journey.standardCart.bc.smallpack` | `smallpack` | New | Business Consumer (bc) site only. Sibling site `bd` and sibling epics (largePack, freight, etc.) are out of scope for this phase — see `project-context.md`. |

---

## 3. Feature Naming Convention

### Pattern

All Features follow a strict dot-separated camelCase path that encodes the full component location:

```
journey.standardCart.[site].[epic].[view].[component][.[subComponent][.[detail][.[detail2]...]]]
```

`journey`, `standardCart`, `[site]`, and `[epic]` are the fixed Epic prefix for this project (see Active Epics table above — currently `journey.standardCart.bc.smallpack`). Everything after the Epic prefix (`[view].[component]...`) is the Feature-specific path.

### Segment Definitions

| Segment | Rules | Examples |
|---------|-------|---------|
| `journey` | Fixed constant for this project | `journey` |
| `standardCart` | Fixed constant for this domain | `standardCart` |
| `[site]` | Fixed per Epic — the site this Epic serves | `bc` (Business Consumer, costco.com — in scope) / `bd` (Business Delivery, costcobusinessdelivery.com — out of scope for this Epic) |
| `[epic]` | The fulfilment/product Epic | `smallpack` (in scope); siblings like `largePack`, `freight` are out of scope for now |
| `[view]` | The top-level page, screen, or event group | `standardCartView`, `standardCheckoutView`, `orderConfirmationView`, `buyAgainView`, `accountListsView`, `productPageView`, `productListingPageView`, `cartSaveForLaterView`, `Event` |
| `[component]` | The primary UI component (or event) on that view | `productTile`, `cartSummaryDisplay`, `checkoutPayments`, `orderSummaryDisplay`, `addToCartCTA` |
| `[subComponent]` | A child component or sub-feature | `quantitySelector`, `shippingMethod`, `billingAddress`, `paymentMethod` |
| `[detail]` / further nesting | A specific behaviour within the subComponent — this project nests multiple levels deep where the real component tree warrants it | `EDD`, `preferredArrivalDate.datePicker`, `shipToWarehouse.checkNearbyWarehouses` |

### Naming Rules

1. Every segment uses **camelCase** — no underscores, hyphens, spaces, or special characters. Exception: the `BOPIW.delivery&PickupDetails` segment carries a legacy `&` from the source sheet — preserve it as given rather than "fixing" it, since it must match the sheet's exact naming; flag it to the human rather than silently renaming.
2. **Acronyms** stay fully uppercase within the camelCase path: `EDD`, `API`, `FSA`, `ID`, `OMS`, `SMS`, `BOPIW`.
3. **Depth (project-specific override):** Because this project's Epic prefix is 4 segments (`journey.standardCart.bc.smallpack`) rather than the generic 3-segment prefix, real Feature paths in this project commonly run 6–9 segments deep, and a few legitimately go to 9. Do not force-flatten a path that the source sheet already defines at that depth — the sheet in `project-context.md` is authoritative for exact Feature paths, not this depth guidance. Only use this rule when constructing a *new* path not already given by the sheet.
4. **One component per Feature.** Do not combine two sibling components into one Feature title.
5. **Every line in the source sheet is its own Feature**, including deeply nested lines — model these as parent/child Features (per §5's "Correct depth for sub-components" rule), not as User Stories. Do not collapse nested sheet lines into a single Feature's AC.

### Correct vs Incorrect Examples

| ✅ Correct | ❌ Incorrect | Problem |
|-----------|-------------|---------|
| `journey.cart.standard.cartView.productTile.quantitySelector` | `journey.cart.standard.cartView.productTile.quantity_selector` | Underscore in segment |
| `journey.cart.standard.checkoutView.shippingOptions.EDD` | `journey.cart.standard.checkoutView.shippingOptions.edd` | Acronym not uppercased |
| `journey.cart.standard.cartView.productTile.deliveryAndPickupDetails` | `journey.cart.standard.cartView.productTile.delivery&PickupDetails` | Special character in segment |

---

## 4. Feature State

Set the initial state on all new Features to **New** unless there is an explicit reason to advance it.

| State | Meaning |
|-------|---------|
| `New` | Created; not yet refined |
| `Ready` | Refined, estimated, and ready for sprint planning |
| `Active` | In progress |
| `Resolved` | Development complete and verified |
| `Removed` | Descoped; retained for audit trail |

---

## 5. Feature Scope Rules

### One Component, One View
A Feature covers exactly one UI component within one view. If the same component appears on multiple views, create one Feature per view.

### Correct depth for sub-components
If a component has meaningfully distinct sub-behaviours, create a parent Feature for the component itself and child Features for each sub-behaviour. The parent Feature covers the container and shared behaviour; child Features cover each variant.

### Do not create Features for API endpoints
Features represent UI components and functional areas visible to the user or the business. Raw API endpoints are not Features — they belong as Backend User Stories under the appropriate UI-level Feature.

### When to split a Feature
Split a Feature into two if:
- Two distinct personas or user journeys interact with what initially appears to be one component.
- The AC for a single component spans more than one view.
- Two sub-behaviours have no shared acceptance criteria and would never be worked together.

---

## 6. Feature Description Template

Every Feature description follows this structure. The **Background** and **Modernization Status** fields are conditional — include, adapt, or omit them based on what was established in the onboarding interview.

```
**Background:**
<Include if a legacy codebase or prior-system context exists. 2–4 sentences describing the
behaviour this Feature replicates, modifies, or introduces. Reference the originating system.
State clearly whether this is As-is, Modified, or New.

If no legacy codebase exists, replace with a source reference: e.g., "Per PRD v1.2, Section 4"
or "Per design file [link]." If this is entirely net-new with no prior reference, write
"Net-new capability — no legacy precedent.">

**Modernization Status:** <Include if one or more modernized repos are available. Format:
Not started | Partial | Complete — one sentence citing the specific file(s) or endpoint(s)
that support this determination, or stating that no corresponding code was found.

Omit this field entirely if no modernized repos are available for this project, or write:
"No modernized repo available — net-new implementation.">

**User Story:**
As a <persona>, I want <capability> so that <value or outcome>.

**Notes:**
<Any outstanding questions, dependencies, design links, or constraints the team needs to be aware
of before refinement. Omit this section if there is nothing to note.>
```

### Personas

| Persona | Use when |
|---------|---------|
| `Member` | The authenticated Costco.com (bc) shopper — the primary user of every smallpack cart/checkout Feature. No secondary or admin persona is confirmed in scope yet; raise it for human review if a Feature appears to need one. |

---

## 7. Acceptance Criteria — Format Rules

### AC is Mandatory
Every Feature must have AC before it enters refinement. A Feature without AC is not refinement-ready regardless of its state.

### AC Format
Every AC item is written as a numbered line starting with `AC` followed by its number. Sub-criteria use decimal notation:

```
AC 1: <top-level acceptance criterion>
 - AC 1.1: <sub-criterion of AC 1>
  - AC 1.1.1: <further sub-criterion of AC 1.1>
AC 2: <next top-level criterion>
 - AC 2.1: <sub-criterion of AC 2>
```

Each AC line is a single, clear, testable statement in plain prose. Do not use Given/When/Then, bullet points, tables, or free-form paragraphs. Every item must be independently verifiable.

### What Feature-Level AC Should Cover

Feature AC operates at the **business behaviour level** — what the user or system experiences, not how the code implements it. Each AC item should answer: "How will we know this Feature is done from a product perspective?"

Cover all of the following that apply:

- **Render conditions** — when and where the component appears
- **Default / initial state** — what the component shows before any user interaction
- **User interactions** — what happens when the user acts on the component
- **State transitions** — how the component changes in response to data or user actions
- **Error states** — what the user sees when something fails
- **Empty states** — what renders when there is no data
- **Edge cases** — boundary conditions called out in the product spec
- **Localisation** — if translations or locale-specific behaviour are required

Do not author **accessibility** or **analytics** acceptance criteria. Neither is documented as AC in this initiative; both remain engineering responsibilities tracked outside AC.

### AC Granularity Rule

Feature AC should be **behaviour-focused and product-readable** — a product manager or QA engineer should be able to verify each item without reading code. Implementation details (specific API endpoints, component library names, CSS classes) belong in User Story AC, not Feature AC.

### AC Completeness Check

Before marking a Feature as `Ready`, verify:
- Every distinct user-visible state has at least one AC item.
- Every error path has an AC item.
- AC items do not contradict each other.
- No AC item requires knowledge of another Feature's implementation to verify.
- AC items do not mention accessibility requirements.
- AC items do not mention analytics requirements.

---

## 8. Feature Writing — Step by Step

Before following these steps for the first time on a project, confirm the available sources via the onboarding interview in `README.md` Section 5. Steps 4 and 5 are conditional on what was established.

1. **Identify the vertical** — which Epic does this belong to?
2. **Identify the view** — which screen is this component on?
3. **Identify the component and depth** — what is the component, and does it have sub-behaviours that warrant child Features?
4. **Construct the title** — apply the dot-path naming convention exactly.
5. **Research the requirement** — this step depends on what is available:
   - *Legacy codebase available:* Locate the relevant files using `LegacyTechStack-Analysis.md`. Confirm the behaviour from active production code only.
   - *No legacy codebase:* Reference the PM artifact, design files, or stakeholder documentation confirmed in the onboarding interview.
6. **Check modernization status** — this step depends on what is available:
   - *Modernized repos available:* Use the tech stack analysis docs to confirm whether this component is Not started, Partial, or Complete, and note the specific file(s)/endpoint(s).
   - *No modernized repos:* Omit Modernization Status or note "Net-new implementation."
7. **Write the description** — Background (or source reference), Modernization Status (if applicable), User Story, and Notes.
8. **Write AC** — cover all states, interactions, errors, and edge cases using `AC N` numbering.
9. **Set state to `New`** — unless instructed otherwise.

---

## 9. Component Pattern Lookup Table

> The Feature path suffixes below are already fixed by the project's source-of-truth backlog sheet (see `project-context.md`). The "Legacy Pattern / Component" column maps each suffix to its legacy code location and is populated as part of `LegacyTechStack-Analysis.md` research — do not guess at a legacy mapping before that analysis is done; leave it as "Pending analysis" until confirmed.

| Legacy Pattern / Component | Feature Path Suffix |
|---------------------------|-------------------|
| `Pending analysis` | `buyAgainView.addToCartCTA` |
| `Pending analysis` | `accountListsView.addToCartCTA` |
| `Pending analysis` | `productPageView.addToCartCTA` |
| `Pending analysis` | `productListingPageView.addToCartCTA` |
| `Pending analysis` | `cartSaveForLaterView.addToCartCTA` |
| `Pending analysis` | `standardCartView.cartPageLoad` / `.emptyCart` / `.cartItemLimits` / `.globalErrorMessage` |
| `Pending analysis` | `standardCartView.cartCountHeader.miniCart` |
| `Pending analysis` | `standardCartView.productTile` (and its many subComponents: `quantitySelector`, `shippingMethod` [+ `.EDD`, `.preferredArrivalDate.datePicker`, `.deliveryDetails`, `.shipToWarehouse.*`, `.BOPIW.*`], `fsaEligibility`, `memberOnlyItem`, `highValueItem`, `linkedFees`, `freeGift`, `itemlevelDiscount`, `rightToRepairClause`, `saveToList`, `saveForLater`, `removeFromCart`, `warrantyAddOns`, `backorderPreorder`, `digitalGiftCardAcknowledgement`) |
| `Pending analysis` | `standardCartView.cobrandedCreditCardMarketingSpot` / `.cartSummaryDisplay[.shippingAndHandling]` / `.marketingContent` / `.changeDeliveryLocation` / `.continueToCheckout` / `.myHealthmyData` / `.renderInterruptPage.MembershipStatus` / `.cartMerge` |
| `Pending analysis` | `standardCheckoutView.shippingAddress` / `.checkoutShippingAddress.*` / `.shipToMultipleAddresses*` |
| `Pending analysis` | `standardCheckoutView.alcoholAgeRestrictionConsent` / `.SMSDeliveryStatusOptIn` |
| `Pending analysis` | `standardCheckoutView.checkoutPayments` (and subComponents: `costcoShopCard`, `costcoWallet`, `creditOrDebitCard[.fsaCard]`, `click2pay`, `affirmLite`, `expressCheckout`, `LNThreatmetrixAPI`, `BillingAddress.*`, `preauthorizationChargeText`) |
| `Pending analysis` | `standardCheckoutView.marketingContent.citiApplication` / `.payerAuth3DSData` |
| `Pending analysis` | `standardCheckoutView.shippingOptions` (and its productTile subtree, mirroring `standardCartView.productTile`, plus `giftMessage`) |
| `Pending analysis` | `standardCheckoutView.orderSummaryDisplay` (and subComponents: `editMembershipNumber`, `retailDeliveryFee`, `developmentFee`, `promoCode`, `nonMemberSurcharge`, `execMemberRewardsCalculation`, `cobrandRewardsMarketingContent`, `placeOrderButtonStates`, `submitOrder.*` incl. `alcoholDeliveryAttestation`, `checkShippingRestriction`, `checkInventory`, `checkEDD`, `addPayment`, `promoCode`, `paymentMethod.*`, `billingAddress`, `submitToOMS[.productTypeFulfillment.perferredArrivalDate][.fraudCheck]`, `recalculateStaleCart`, `saveTheSale`, `warranty`, `shipToWarehouse`, `BOPIW`) |
| `Pending analysis` | `standardCheckoutView.myHealthmyData` |
| `Pending analysis` | `orderConfirmationView.orderConfirmationStatus` / `.viewOrderCTA` / `.continueShoppingCTA` / `.marketingContent` / `.myHealthmyData` |
| `Pending analysis` | `Event.abandonedCartEvent` / `Event.myHealthmyData.{cart,checkout,orderConfirmation}` / `Event.orderConfirmationEmail` |

**How this table is maintained:**
- The Feature Path Suffix column is fixed by the source sheet — do not rename or restructure these without human sign-off (component boundaries are a product decision).
- The Legacy Pattern / Component column is filled in during legacy codebase research (`LegacyTechStack-Analysis.md`) — update each row with the actual legacy file/class once confirmed active in production code.

---

## 10. Quick Reference Checklist

Before saving a Feature as `New`:

- [ ] Feature path follows the naming convention in Section 3 exactly
- [ ] Every segment is camelCase — no underscores, hyphens, or special characters
- [ ] Feature is parented under the correct Epic
- [ ] Description contains a Background (or source reference), User Story, and Notes (if applicable)
- [ ] If modernized repos are available: Modernization Status cites the specific file(s)/endpoint(s) checked, or states none were found
- [ ] If no modernized repos: Modernization Status is omitted or notes "Net-new implementation"
- [ ] AC is written using `AC 1`, `AC 1.1`, `AC 1.1.1` numbering — no Given/When/Then, no bullets
- [ ] AC covers all user-visible states, interactions, errors, and edge cases
- [ ] AC is product-readable — no implementation details in Feature-level AC
- [ ] Feature scope is limited to one component in one view

---

## 11. Saving Newly Created Features

When a new Feature has been created, save it automatically — you do not need to wait for explicit user approval to write the file. Create a new folder within `features/` at the root of this workspace, then write the Feature `.md` file into that folder.

- **Naming convention for the folder:** Use a logical name derived from the Feature path (e.g., the last two or three segments in kebab-case).
- **After saving:** Surface the file so the human can review and refine it. The saved file is a draft, not a finished work item.
- **Do not overwrite** an existing Feature folder. If a folder with the same logical name already exists, create a distinct, clearly named folder instead.
- **Child User Stories live in this same folder**, not in a subfolder — see story guide Section 10 for the file naming convention. A Feature folder with its stories should look like:
  ```
  features/order-summary-promo-code/
    order-summary-promo-code.md
    order-summary-promo-code--ui-development.md
    order-summary-promo-code--api-integration.md
    order-summary-promo-code--backend.md
    order-summary-promo-code--qa.md
  ```
