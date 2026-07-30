# journey.standardCart.bc.smallpack.standardCartView.productTile.shippingMethod.shipToWarehouse

**State:** New

---

**Background:**
On the legacy WebSphere Commerce cart (`ItemDeliveryOptions.jsp`, `CartOrderItem_UI.jspf`), a product tile's shipping-method group can offer a "warehouse pickup" style option that is actually two distinct fulfillment modes sharing one UI slot: **BOPIW** (Buy Online, Pickup In Warehouse — the item is already in stock on the shelf at a warehouse today) and **Ship to Warehouse (STW)** — this Feature. STW applies to items that are not eligible for standard ship-to-home parcel delivery; instead, the item ships from a regional depot to the member's chosen Costco warehouse for pickup, on an estimated-delivery-date (EDD) timeline rather than a same/next-day timeline. Eligibility is driven by an item-level catalog attribute (`XCATENTRYOMS.SHIPTOWAREHOUSE`), not a member preference toggle. This is an **As-is** port: replicate current STW behavior on the modernized stack unless the team decides to change it during refinement.

Key legacy references: eligibility/availability algorithm in `GetPickUpAvailabilityFromOMSTaskCmdImpl.java` (lines 164–263); state machine in `AjaxPickUpWarehouseUpdateCmdImpl.java` (`updateSTWData()`, lines 586–649); UI in `Item/ItemDeliveryOptions.jsp` (lines 707–750) and `Item/WarehousePickup/OrderLineWarehousePickupSelector.jsp`; cart-merge rule in `AjaxWarehouseUpdateNonGenericCmdImpl.java` (lines 168–169, 218–219); order-level home-address bypass in `CostcoSelectShippingCmdImpl.java` (line 296, via `OrderHelper.getIsShipToWarehouseOrder`).

**Modernization Status:**
- **Backend: Not started.** `OMSOrderDetailBuilderStandard.java:51-53` hardcodes `orderDetail.setPickWarehouseNo(0)` and `orderDetail.setShipToWarehouse(0)` for the standard (parcel-shipped/smallpack) order path, with an explicit TODO comment that these values are placeholders. The OpenAPI contract (`openapi.yaml:3014-3021`) also has no `FulfillmentType`/`ShippingMode` value representing warehouse pickup or ship-to-warehouse. No ship-to-warehouse value is ever set for smallpack orders today.
- **Frontend: Not confirmed — needs direct verification.** `CartProductTile.tsx` → `ShippingSection.tsx` → `ShippingMolecule` is the confirmed generic shipping-method selector shell rendered per product tile, but the analysis pass behind `FrontendModTechStack-Analysis.md` did not identify any ship-to-warehouse-specific behavior inside it (warehouse address display, STW-specific EDD, or a "Check Nearby Warehouses" trigger). Do not treat this as a confirmed "Not started" — it means STW was not specifically investigated in that pass. Verify directly against `ShippingMolecule` before estimating.

**User Story:**
As a Member, I want to see when an item in my cart will ship to a Costco warehouse for pickup instead of to my home, along with which warehouse and when it will arrive, so that I know where and when to pick up my order.

**Notes:**
- **Scope boundary:** The actual warehouse-search/selection experience triggered by "Check Nearby Warehouses" is modeled as its own child Feature, `...shippingMethod.shipToWarehouse.checkNearbyWarehouses`, per the naming convention's example nesting and the "correct depth for sub-components" rule. This Feature's AC covers the trigger and the resulting state changes on the product tile, not the warehouse-picker UI itself.
- **External dependency:** In the legacy system, the nearby-warehouse picker is not server-rendered — the "Check Nearby Warehouses" button publishes a `changeMyWarehouseSideBar` event to a React component living outside the WCS/JSP codebase (`RWDStaticAssets/js/checkout/orderitems.js:303-306`). Confirm with the frontend team whether the modernized `ShippingMolecule`/drawer is that same successor component before scoping the child Feature.
- **Exact member-facing copy is not available from this codebase.** Legacy resource-bundle strings (`ORD_WAREHOUSE_PICKUP_LABEL_STW`, `ERR_PICKUP_UNAVAILABLE_CART`, the nearby-warehouses button copy, etc.) are stored in the WCS database, not in source. Source exact copy from the content/product team before final refinement.
- **Known legacy edge case to carry forward or explicitly retire:** items flagged as both STW-eligible and BOPIW-eligible ("STW tagged as BOPIW") have a documented historical shipping-fee calculation bug fixed in `CalculateShippingTaskCmdImpl.java:371-374`. Confirm with the team whether this dual-eligible edge case still needs to be replicated on the new backend or whether product wants to simplify it away during migration.
- **Backend build gap is a launch blocker, not just a documentation gap:** because ship-to-warehouse is hardcoded to `0` in `OMSOrderDetailBuilderStandard.java` for the standard order path, this Feature cannot go live on the modernized backend until that gap is closed — flag for planning/sequencing.
- No quantity-vs-depot-stock check was found in the legacy STW availability logic (unlike BOPIW, which does check `maxUnitsAvailable` against ordered quantity). Confirm with product/QA whether this asymmetry is intentional before writing QA test cases.

---

## Acceptance Criteria

AC 1: The product tile's shipping method options include a ship-to-warehouse option when the item carries a ship-to-warehouse eligibility designation from the product catalog.
 - AC 1.1: Item eligibility for the ship-to-warehouse option is determined solely by the item's catalog designation, not by a member-facing toggle or preference.
 - AC 1.2: If the same item is also eligible for in-stock warehouse pickup, the product tile shows the label and status appropriate to whichever mode currently applies to that item, rather than showing both simultaneously.
 - AC 1.3: The ship-to-warehouse option displays a "Members Only" indicator.

AC 2: When the ship-to-warehouse option is selected for a product tile, the tile displays the name and address of the warehouse the item will be shipped to for pickup.

AC 3: When the ship-to-warehouse option is selected, the product tile displays an estimated delivery date for when the item will arrive at the selected warehouse, distinct from a same-day or next-day pickup message.

AC 4: The system checks current depot inventory availability for the item before the ship-to-warehouse option can be selected or remain selected.
 - AC 4.1: If depot availability is in-stock or low-stock, the ship-to-warehouse option displays as available along with its estimated delivery date.
 - AC 4.2: If depot availability shows no stock, the ship-to-warehouse option displays as unavailable and the product tile shows an error notification.

AC 5: When the ship-to-warehouse option is unavailable for the member's currently selected warehouse, the product tile displays a control that lets the member look for other nearby warehouses without leaving the cart page.

AC 6: If the member has more than one ship-to-warehouse item in the cart destined for different warehouses, the cart displays a notification informing the member their items will be picked up from different warehouse locations.

AC 7: If the estimated delivery date for a ship-to-warehouse item changes as a result of the member selecting a different warehouse, the product tile displays a notification with the updated estimated delivery date.

AC 8: Two ship-to-warehouse line items for the same item combine into a single cart line only when both are destined for the same warehouse; if they target different warehouses, they remain as separate line items.

AC 9: When every item in the order is a ship-to-warehouse item, the checkout flow does not require the member to provide a home shipping address.

AC 10: Selecting the ship-to-warehouse option for one product tile does not change the quantity, price, or shipping method selection of any other product tile in the cart.
