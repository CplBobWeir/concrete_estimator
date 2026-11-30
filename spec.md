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

Each entry may have an optional name for identification.

Project-wide estimate settings:

- Material waste allowance, as a percentage.
- Concrete capacity per truck, in cubic yards per truck.
- Material rate, in US dollars per cubic yard.
- Labor rate, in US dollars per cubic yard.
- Delivery charge, in US dollars per truck.

All dimensions and truck capacity must be greater than zero. Quantities must be positive whole numbers. Waste allowance and cost rates may be zero but not negative. An estimate requires at least one valid shape entry and valid project-wide settings. Do not assume default prices or truck capacity.

## Calculations

Convert dimensions to feet before calculating cubic feet, then divide by 27 cubic feet per cubic yard. Multiply each shape's volume by its quantity.

- **Slab volume:** `length_ft × width_ft × (thickness_in ÷ 12) ÷ 27 × quantity`
- **Footing volume:** `length_ft × width_ft × (depth_in ÷ 12) ÷ 27 × quantity`
- **Column volume:** `π × (diameter_in ÷ 24)² × height_ft ÷ 27 × quantity`
- **Base volume:** sum of all shape-entry volumes before waste.
- **Waste volume:** `base_volume × (waste_percent ÷ 100)`
- **Order volume:** `base_volume + waste_volume`
- **Truck count:** round up `order_volume ÷ truck_capacity` to the next whole truck.
- **Material cost:** `order_volume × material_rate`
- **Labor cost:** `order_volume × labor_rate`
- **Delivery cost:** `truck_count × delivery_charge`
- **Total cost:** material cost + labor cost + delivery cost.

Keep full precision during calculations. Display volumes to two decimal places in cubic yards, costs to two decimal places in US dollars, and truck count as a whole number. Always show units with numerical outputs.

## Outputs

Show:

- Volume for each shape entry and the combined base volume, in cubic yards.
- Waste allowance, including the entered percentage and its volume in cubic yards.
- Adjusted order volume, in cubic yards.
- Estimated number of trucks, in trucks.
- Material, labor, and delivery costs, plus total estimated cost, in US dollars.

## Screens

The app is a single-page estimator with three straightforward areas:

1. **Concrete items:** separate sections for slabs, footings, and cylindrical columns. Each section supports adding and removing entries, editing dimensions and quantity, and optionally naming an entry.
2. **Estimate settings:** fields for waste allowance, truck capacity, and the three cost rates.
3. **Estimate summary:** item and project volumes, truck count, cost breakdown, and total. Keep the summary visible after valid inputs; show clear inline validation messages for invalid or missing values.

Use clear labels that include the expected units. The layout should remain usable on narrow screens and with keyboard navigation.

## Out of scope

- Structural or engineering design, reinforcement, formwork, excavation, pumping, taxes, and other costs not listed in the inputs.
- Irregular or non-rectangular slabs and footings; footings are rectangular prisms.
- Non-cylindrical columns.
- Live material pricing, supplier selection, route scheduling, user accounts, saved projects, or a backend service.

## Platform and structure

Host the app as a static GitHub Pages site built from one `index.html` file. Keep the page markup, styles, and client-side calculation logic in that file. No framework, build step, backend, or external service is required. Estimate inputs remain in the current browser page and are not persisted.

## Validation cases

1. **Combined shapes, waste, trucks, and costs:** enter one slab measuring 12 ft by 10 ft by 6 in; two footings each measuring 3 ft by 2 ft by 12 in; and one cylindrical column measuring 24 in in diameter by 10 ft high. Set waste to 10%, truck capacity to 2 yd³ per truck, material rate to $150.00 USD per yd³, labor rate to $75.00 USD per yd³, and delivery charge to $100.00 USD per truck. Expected displayed results: base volume 3.83 yd³; waste volume 0.38 yd³; order volume 4.21 yd³; 3 trucks; material cost $631.99 USD; labor cost $315.99 USD; delivery cost $300.00 USD; total cost $1,247.98 USD.
2. **Validation:** zero or negative dimensions, zero or negative truck capacity, non-positive or fractional quantities, negative waste, and negative cost rates must be rejected with a clear message; do not present a valid-looking estimate until the inputs are corrected.
