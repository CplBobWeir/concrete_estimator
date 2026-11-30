# Concrete Quantity and Cost Estimator

## Purpose

Provide a straightforward preliminary estimate of concrete volume, material waste, delivery truck count, and material, labor, and delivery costs for a project containing multiple slabs, rectangular footings, and cylindrical columns.

## Users

People preparing a preliminary concrete order and cost estimate for a small construction project. The app provides estimates based on user-entered dimensions and rates; it does not replace professional engineering or supplier quotes.

## Inputs

Users can add multiple entries of each concrete shape. Each entry has a quantity and dimensions:

- **Slab:** length and width in feet; thickness in inches.
- **Footing:** rectangular length and width in feet; depth in inches.
- **Cylindrical column:** diameter in inches; height in feet.
- **Quantity:** positive whole number for each entry.

When adding an entry, all its dimensions and quantity are required; fields for shape types not being used do not need values. Each entry may have an optional name for identification. Dimension values may be finite decimals.

Required project-wide estimate settings:

- Material waste allowance, in percent.
- Concrete capacity per truckload, in cubic yards per truckload.
- Material rate, in US dollars per cubic yard.
- Labor rate, in US dollars per cubic yard.
- Delivery charge, in US dollars per truckload.

Clearly mark every required field and show its unit in its label. All numeric inputs must be finite. Dimensions and truck capacity must be greater than zero. Quantities must be positive whole numbers. Waste allowance and cost rates may be zero but not negative. Waste, dimensions, capacity, and rates may be finite decimals where applicable. An estimate requires at least one valid shape entry and valid project-wide settings. Do not assume default prices or truck capacity.

## Calculations

Convert dimensions to feet before calculating cubic feet, then divide by 27 cubic feet per cubic yard. Multiply each shape's volume by its quantity.

- **Slab volume:** `length_ft × width_ft × (thickness_in ÷ 12) ÷ 27 × quantity`
- **Footing volume:** `length_ft × width_ft × (depth_in ÷ 12) ÷ 27 × quantity`
- **Column volume:** `π × (diameter_in ÷ 24)² × height_ft ÷ 27 × quantity`
- **Base volume:** sum of all shape-entry volumes before waste.
- **Waste volume:** `base_volume × (waste_percent ÷ 100)`
- **Order volume:** `base_volume + waste_volume`
- **Truckload count:** round up `order_volume ÷ truck_capacity` to the next whole truckload. A partial final truckload counts as one full truckload.
- **Material cost:** `order_volume × material_rate`
- **Labor cost:** `base_volume × labor_rate`
- **Delivery cost:** `truckload_count × delivery_charge`. Charge the full delivery rate for every truckload, including a partially filled final truckload.
- **Total cost:** material cost + labor cost + delivery cost.

Keep full precision during calculations and round only displayed results. Display volumes to two decimal places in cubic yards, costs to two decimal places in US dollars, and truckload count as a whole number. Always show units with numerical outputs.

## Outputs

Show:

- Volume for each shape entry and the combined base volume, in cubic yards.
- Waste allowance, including the entered percentage and its volume in cubic yards.
- Adjusted order volume, in cubic yards.
- Estimated number of truckloads, in truckloads. This is a delivery-load estimate, not a count of distinct physical vehicles.
- Material, labor, and delivery costs, plus total estimated cost, in US dollars.

## Screens

The app is a single-page estimator with three straightforward areas:

1. **Concrete items:** separate sections for slabs, footings, and cylindrical columns. Each section supports adding and removing entries, editing dimensions and quantity, and optionally naming an entry.
2. **Estimate settings:** fields for waste allowance, truck capacity, and the three cost rates.
3. **Estimate summary:** item and project volumes, truckload count, cost breakdown, and total. Provide a **Calculate** button. On activation, validate all required inputs; highlight invalid or missing fields and show clear inline messages. Withhold results while any required input is invalid. After any input changes, clear or withhold the previous estimate until the user calculates again with valid inputs.

Use clear labels that include the expected units. The layout should remain usable on narrow screens and with keyboard navigation.

## Out of scope

- Structural or engineering design, reinforcement, formwork, excavation, pumping, taxes, and other costs not listed in the inputs.
- Irregular or non-rectangular slabs and footings; footings are rectangular prisms.
- Non-cylindrical columns.
- Live material pricing, supplier selection, route scheduling, user accounts, saved projects, or a backend service.

## Design review

The following records the seven suggestions from the design review. The proposed outcomes reflect the current specification, but each remains **pending teammate confirmation**.

1. **Labor-cost basis**
   - **Proposed decision:** Accept. Calculate labor using base concrete volume before waste.
   - **Reasoning:** Labor priced per cubic yard should represent concrete placed; material waste increases the order volume but not the designed volume being placed.
   - **Status:** Pending teammate confirmation.

2. **Truckload and delivery assumptions**
   - **Proposed decision:** Accept. Treat the rounded-up quantity as truckloads/deliveries, and charge the full delivery rate for every load, including a partially filled final load.
   - **Reasoning:** This is a simple, explicit estimate model and avoids implying that the result counts distinct physical vehicles or prorates delivery.
   - **Status:** Pending teammate confirmation.

3. **Calculation flow and invalid-input behavior**
   - **Proposed decision:** Accept. Use a Calculate button, highlight invalid or missing fields, and withhold results until all required inputs are valid. Clear or withhold stale results after edits until recalculation.
   - **Reasoning:** An explicit action and clear feedback reduce the risk of users relying on an incomplete or outdated estimate.
   - **Status:** Pending teammate confirmation.

4. **Input precision and result rounding**
   - **Proposed decision:** Accept. Allow finite decimal inputs where appropriate, calculate using full precision, and round only displayed results.
   - **Reasoning:** Decimal dimensions and rates are useful for real estimates, while avoiding intermediate rounding preserves calculation accuracy.
   - **Status:** Pending teammate confirmation. In the combined validation case, the full-precision total rounds to $1,219.25 USD, while the separately displayed rounded material, labor, and delivery costs add to $1,219.26 USD. Teammates should confirm whether to accept this possible $0.01 USD display difference or make the displayed total equal the sum of displayed components.

5. **Calculation validation coverage**
   - **Proposed decision:** Accept. Add cases for zero waste, an order exactly at truck capacity, and an order slightly above capacity.
   - **Reasoning:** These cases exercise the waste calculation and the boundary behavior of rounding truckloads upward.
   - **Status:** Pending teammate confirmation.

6. **Required fields and units**
   - **Proposed decision:** Accept. Clearly identify required inputs and include expected units in their labels.
   - **Reasoning:** The estimate depends on user-provided rates and truck capacity, so clearly marked fields avoid hidden defaults and unit confusion.
   - **Status:** Pending teammate confirmation.

7. **Printing or exporting estimates**
   - **Proposed decision:** Reject for the initial project scope; do not add printing or exporting.
   - **Reasoning:** These features are unnecessary for the initial estimator and would expand its scope beyond the core calculations and on-page summary.
   - **Status:** Pending teammate confirmation.

## Platform and structure

Host the app as a static GitHub Pages site built from one `index.html` file. Keep the page markup, styles, and client-side calculation logic in that file. No framework, build step, backend, or external service is required. Estimate inputs remain in the current browser page and are not persisted.

## Validation cases

1. **Combined shapes, waste, truckloads, and costs:** enter one slab measuring 12 ft by 10 ft by 6 in; two footings each measuring 3 ft by 2 ft by 12 in; and one cylindrical column measuring 24 in in diameter by 10 ft high. Set waste to 10%, truck capacity to 2 yd³ per truckload, material rate to $150.00 USD per yd³, labor rate to $75.00 USD per yd³, and delivery charge to $100.00 USD per truckload. Expected displayed results: base volume 3.83 yd³; waste volume 0.38 yd³; order volume 4.21 yd³; 3 truckloads; material cost $631.99 USD; labor cost $287.27 USD; delivery cost $300.00 USD; total cost $1,219.25 USD using full-precision costs.
2. **Zero waste:** enter one slab measuring 9 ft by 9 ft by 4 in, set waste to 0%, truck capacity to 2 yd³ per truckload, and all cost rates to $0.00 USD per their applicable units. Expected results: base volume 1.00 yd³; waste volume 0.00 yd³; order volume 1.00 yd³; 1 truckload.
3. **Exact truck capacity:** use the same slab and zero waste, set truck capacity to 1 yd³ per truckload, material and labor rates to $0.00 USD per yd³, and delivery charge to $0.00 USD per truckload. Expected order volume is 1.00 yd³ and the estimate is 1 truckload.
4. **Slightly over truck capacity:** enter one slab measuring 9 ft by 9 ft by 4.04 in, set waste to 0%, truck capacity to 1 yd³ per truckload, material and labor rates to $0.00 USD per yd³, and delivery charge to $0.00 USD per truckload. Expected order volume is 1.01 yd³ and the estimate is 2 truckloads.
5. **Validation:** zero or negative dimensions, zero or negative truck capacity, non-positive or fractional quantities, non-finite numeric values, negative waste, and negative cost rates must be rejected with a clear message. Do not present a valid-looking estimate until the user corrects invalid or missing required inputs.
