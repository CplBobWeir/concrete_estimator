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

- Volume for each physical item and each shape-entry subtotal, in cubic yards; when an entry quantity is greater than one, show both the per-item volume and the quantity-adjusted subtotal. Also show the combined base volume.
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

## Team workflow

The responsibility split below is provisional and pending teammate confirmation. These roles are not assigned to named individuals.

- **Repository owner:** concrete volume calculations, shape inputs, unit conversions, and input validation.
- **Second team member:** waste calculations, truckload estimates, cost calculations, and the results interface.
- **Both team members:** validation testing, documentation, interface improvements, and presentation preparation.

Each team member will:

- Enter their own AI prompts and ensure the prompt log identifies who entered each prompt.
- Make their own GitHub commits.
- Pull the latest shared changes before each work session.
- Push changes after they pass validation; rerun the documented validation plan after every application change.
- Export their own agent chats before final submission.

## Platform and structure

Host the app as a static GitHub Pages site built from one `index.html` file. Keep the page markup, styles, and client-side calculation logic in that file. No framework, build step, backend, or external service is required. Estimate inputs remain in the current browser page and are not persisted.

## Validation plan

**Verification status:** The calculations and expected outputs below require independent team verification before building.

### Sources

- The rectangular-prism formula `length × width × height` follows the cuboid volume example in [Math Is Fun, Volume](https://www.mathsisfun.com/geometry/volume.html).
- The cylindrical formula `π × radius² × height` follows [Math Is Fun, Cylinder](https://www.mathsisfun.com/geometry/cylinder.html).
- [NIST Guide to the SI, Appendix B.8](https://www.nist.gov/pml/special-publication-811/nist-guide-si-appendix-b-conversion-factors/nist-guide-si-appendix-b8) lists the exact factors `1 ft = 0.3048 m`, `1 in = 0.0254 m`, and `1 yd = 0.9144 m`. Their ratios give `12 in = 1 ft` and `3 ft = 1 yd`; cubing the latter gives `27 ft³ = 1 yd³`. Thus, convert inches to feet by dividing by 12 and cubic feet to cubic yards by dividing by 27.
- Waste, truckload, and cost rules are the estimator's specified business rules, not geometric conversions from these references.

### Hand-worked cases

Use full precision for the steps below. Display volumes to two decimal places in cubic yards, costs to two decimal places in US dollars, and truckload counts as whole truckloads. Cost values are calculated from the unrounded volumes and rates.

1. **One slab**
   - **Inputs:** One slab; length 12 ft; width 10 ft; thickness 6 in; quantity 1; waste 0%; capacity 1 yd³ per truckload; material rate $0.00 USD per yd³; labor rate $0.00 USD per yd³; delivery charge $0.00 USD per truckload.
   - **Calculation:** Thickness = `6 in ÷ (12 in/ft) = 0.5 ft`. Slab volume = `12 ft × 10 ft × 0.5 ft = 60 ft³`. Convert to cubic yards: `60 ft³ ÷ (27 ft³/yd³) = 2.222222... yd³`. Base volume = `2.222222... yd³`; waste volume = `2.222222... yd³ × 0% = 0 yd³`; order volume = `2.222222... yd³`. Truckloads = `ceil(2.222222... yd³ ÷ 1 yd³/truckload) = 3 truckloads`. Material, labor, and delivery costs are each `$0.00 USD` because their rates are zero; total cost is `$0.00 USD`.
   - **Expected display:** Slab and base volume `2.22 yd³`; waste `0.00 yd³`; order `2.22 yd³`; `3 truckloads`; each cost and total `$0.00 USD`.

2. **Two rectangular footings**
   - **Inputs:** One footing entry; length 3 ft; width 2 ft; depth 12 in; quantity 2; waste 0%; capacity 1 yd³ per truckload; material rate $0.00 USD per yd³; labor rate $0.00 USD per yd³; delivery charge $0.00 USD per truckload.
   - **Calculation:** Depth = `12 in ÷ (12 in/ft) = 1 ft`. One footing volume = `3 ft × 2 ft × 1 ft = 6 ft³`, or `6 ft³ ÷ (27 ft³/yd³) = 0.222222... yd³`. Entry volume = `0.222222... yd³ × 2 = 0.444444... yd³`. Base volume = `0.444444... yd³`; waste volume = `0 yd³`; order volume = `0.444444... yd³`. Truckloads = `ceil(0.444444... yd³ ÷ 1 yd³/truckload) = 1 truckload`. Material, labor, and delivery costs are each `$0.00 USD`; total cost is `$0.00 USD`.
   - **Expected display:** Each footing `0.22 yd³`; entry and base volume `0.44 yd³`; waste `0.00 yd³`; order `0.44 yd³`; `1 truckload`; each cost and total `$0.00 USD`.

3. **One cylindrical column**
   - **Inputs:** One cylindrical column; diameter 24 in; height 10 ft; quantity 1; waste 0%; capacity 1 yd³ per truckload; material rate $0.00 USD per yd³; labor rate $0.00 USD per yd³; delivery charge $0.00 USD per truckload.
   - **Calculation:** Radius = `24 in ÷ 2 = 12 in`, then `12 in ÷ (12 in/ft) = 1 ft`. Column volume = `π × (1 ft)² × 10 ft = 10π ft³`. Convert to cubic yards: `10π ft³ ÷ (27 ft³/yd³) = 1.163552834... yd³`. Base volume = `1.163552834... yd³`; waste volume = `0 yd³`; order volume = `1.163552834... yd³`. Truckloads = `ceil(1.163552834... yd³ ÷ 1 yd³/truckload) = 2 truckloads`. Material, labor, and delivery costs are each `$0.00 USD`; total cost is `$0.00 USD`.
   - **Expected display:** Column and base volume `1.16 yd³`; waste `0.00 yd³`; order `1.16 yd³`; `2 truckloads`; each cost and total `$0.00 USD`.

4. **Combined project with waste and costs**
   - **Inputs:** One slab measuring 12 ft by 10 ft by 6 in, quantity 1; two footings each measuring 3 ft by 2 ft by 12 in; one cylindrical column measuring 24 in in diameter by 10 ft high, quantity 1; waste 10%; capacity 2 yd³ per truckload; material rate $150.00 USD per yd³; labor rate $75.00 USD per yd³; delivery charge $100.00 USD per truckload.
   - **Shape calculations:** Slab = `12 ft × 10 ft × (6 in ÷ (12 in/ft)) ÷ (27 ft³/yd³) = 2.222222222... yd³`. One footing = `3 ft × 2 ft × (12 in ÷ (12 in/ft)) ÷ (27 ft³/yd³) = 0.222222222... yd³`; two-footing entry subtotal = `2 × 0.222222222... yd³ = 0.444444444... yd³`. Column = `π × (24 in ÷ (24 in/ft))² × 10 ft ÷ (27 ft³/yd³) = 1.163552834... yd³`.
   - **Project calculations:** Base = `2.222222222... yd³ + 0.444444444... yd³ + 1.163552834... yd³ = 3.830219501... yd³`. Waste = `3.830219501... yd³ × 0.10 = 0.383021950... yd³`. Order = `3.830219501... yd³ + 0.383021950... yd³ = 4.213241451... yd³`. Truckloads = `ceil(4.213241451... yd³ ÷ (2 yd³/truckload)) = 3 truckloads`.
   - **Cost calculations:** Material = `4.213241451... yd³ × $150.00 USD/yd³ = $631.986217... USD`. Labor = `3.830219501... yd³ × $75.00 USD/yd³ = $287.266462... USD`. Delivery = `3 truckloads × $100.00 USD/truckload = $300.00 USD`. Full-precision total = `$631.986217... USD + $287.266462... USD + $300.00 USD = $1,219.252680... USD`.
   - **Expected display:** Slab `2.22 yd³`; each footing `0.22 yd³`; two-footing entry subtotal `0.44 yd³`; column `1.16 yd³`; base `3.83 yd³`; waste `10%` and `0.38 yd³`; order `4.21 yd³`; `3 truckloads`; material `$631.99 USD`; labor `$287.27 USD`; delivery `$300.00 USD`; total `$1,219.25 USD`.
   - **Rounding note:** Independently rounding the three displayed costs and adding them gives `$1,219.26 USD`, while rounding the full-precision total gives `$1,219.25 USD`. The difference is `$0.01 USD`; do not silently adjust either result. The policy for reconciling displayed line items and total remains pending teammate confirmation in the Design review.

### Property checks

- **Volume:** For positive dimensions and quantity, each shape volume is positive. Doubling any slab or footing dimension, or its quantity, doubles its volume. Doubling a column's diameter quadruples its volume; doubling its height or quantity doubles its volume. The combined base volume equals the sum of its entry volumes. Equivalent dimensions after exact unit conversion produce the same volume.
- **Waste:** At `0%`, waste volume is `0 yd³` and order volume equals base volume. For nonnegative waste, order volume is at least base volume. Increasing the waste percentage cannot decrease waste or order volume.
- **Truck capacity:** For positive order volume and capacity, truckloads equal `ceil(order volume ÷ capacity)` and are a whole-number count. Increasing order volume cannot decrease truckloads; increasing capacity cannot increase truckloads. An order exactly equal to capacity needs one truckload, while any positive amount above capacity requires another truckload.
- **Costs:** Material cost equals order volume times material rate; labor cost equals base volume times labor rate; delivery cost equals truckloads times delivery charge. Zero rates produce `$0.00 USD` for that cost. Raising a nonnegative rate or delivery charge cannot reduce its corresponding cost. The full-precision total equals the sum of the three full-precision costs; displayed values are rounded independently as explained in the combined-project case.

### Edge cases

5. **Zero waste and exact truck capacity**
   - **Inputs:** One slab measuring 9 ft by 9 ft by 4 in; quantity 1; waste 0%; capacity 1 yd³ per truckload; all cost rates and delivery charge `$0.00 USD` in their specified units.
   - **Calculation:** Thickness = `4 in ÷ (12 in/ft) = 1/3 ft`. Volume = `9 ft × 9 ft × (1/3 ft) = 27 ft³`; `27 ft³ ÷ (27 ft³/yd³) = 1 yd³`. Waste = `1 yd³ × 0% = 0 yd³`. Order = `1 yd³`; truckloads = `ceil(1 yd³ ÷ (1 yd³/truckload)) = 1 truckload`.
   - **Expected display:** Base `1.00 yd³`; waste `0.00 yd³`; order `1.00 yd³`; `1 truckload`; all costs `$0.00 USD`.

6. **Decimal dimension slightly above capacity**
   - **Inputs:** One slab measuring 9 ft by 9 ft by 4.04 in; quantity 1; waste 0%; capacity 1 yd³ per truckload; all cost rates and delivery charge `$0.00 USD` in their specified units. The finite decimal thickness is valid.
   - **Calculation:** Thickness = `4.04 in ÷ (12 in/ft) = 0.336666... ft`. Volume = `9 ft × 9 ft × 0.336666... ft = 27.27 ft³`; `27.27 ft³ ÷ (27 ft³/yd³) = 1.01 yd³`. Waste = `0 yd³`; order = `1.01 yd³`; truckloads = `ceil(1.01 yd³ ÷ (1 yd³/truckload)) = 2 truckloads`.
   - **Expected display:** Base and order `1.01 yd³`; waste `0.00 yd³`; `2 truckloads`; all costs `$0.00 USD`.

7. **Invalid input handling**
   - **Negative dimension input:** slab length 9 ft, width `-9 ft`, thickness 4 in, quantity 1, with all other required settings valid. Expected: highlight width, show an error, and withhold the estimate.
   - **Missing input:** slab length 9 ft, width blank, thickness 4 in, quantity 1, with all other required settings valid. Expected: highlight width, show a required-field message, and withhold the estimate.
   - **Zero truck capacity:** valid slab dimensions 9 ft by 9 ft by 4 in and quantity 1, but capacity `0 yd³ per truckload`, with all other required settings valid. Expected: highlight capacity, show an error, and withhold the estimate.
   - **Additional invalid values:** zero or negative dimensions, non-positive or fractional quantities, negative waste, negative cost rates, and non-finite numeric values must each be rejected with a clear message. Do not show a valid-looking result while any required input is missing or invalid.
