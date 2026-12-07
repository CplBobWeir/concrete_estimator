# Concrete Estimator

**Team:** Two Guys, a Guy, and a Dream
**Course:** Brigham Young University | CCE 270 | Final Project

## Project Overview

The Concrete Estimator is a preliminary planning tool for concrete quantity and cost estimates. It helps users enter multiple slabs, rectangular footings, and cylindrical columns, then review concrete volumes, a waste allowance, an adjusted order volume, and the estimated number of truckloads.

This is an independent student project. It is not an official Brigham Young University product or endorsement and does not replace professional engineering or supplier quotes.

## Team and Branding

The application uses an existing BYU-inspired visual theme based on navy blue, royal blue, white, and light gray. The interface identifies the team as **Two Guys, a Guy, and a Dream** and shows **Brigham Young University | CCE 270 | Final Project**.

## Implemented Features

- Responsive, single-page construction-themed interface.
- Add and remove entries for:
  - Rectangular slabs
  - Rectangular footings
  - Cylindrical columns
- Optional names and required dimensions and quantities for each concrete entry.
- Estimate-settings fields for:
  - Waste allowance
  - Truck capacity
  - Material rate
  - Labor rate
  - Delivery charge
- Slab, footing, and column volume calculations using full internal precision.
- Inch-to-foot and cubic-foot-to-cubic-yard conversions.
- Quantity-adjusted item and shape-entry subtotals.
- Combined base concrete volume.
- Waste-volume and adjusted-order-volume calculations.
- Truckload calculation rounded up to the next whole truckload.
- Inline numeric validation for implemented volume, waste, and truckload calculations.
- Stale-result clearing after input changes.
- Accessible labels, field errors, responsive layouts, and keyboard-friendly add/remove controls.

## Pending Features

The repository does **not** yet support completed material, labor, delivery, or total cost calculations. The current summary deliberately displays cost placeholders.

The following items are not yet claimed as complete:

- Material, labor, delivery, and total cost results.
- Cost-specific validation and final cost/rate edge-case testing.
- Independent verification of all pending specification decisions.
- Verified GitHub Pages deployment.
- Final application screenshots.
- Final rubric review.
- Printing or exporting, which is outside the initial project scope.

## Using the Estimator

1. Open `index.html` in a browser or use a local static-server URL.
2. Add one or more slabs, rectangular footings, or cylindrical columns.
3. Enter each entry's required dimensions and positive whole-number quantity.
4. Enter the waste allowance, truck capacity, material rate, labor rate, and delivery charge.
5. Select **Calculate**.
6. Review the volume, waste, order, and truckload outputs.

Inputs that are missing or invalid should be corrected before calculating. After an input changes, calculate again to refresh the estimate.

## Units

### Inputs

| Input | Unit |
| --- | --- |
| Slab length and width | feet (`ft`) |
| Slab thickness | inches (`in`) |
| Footing length and width | feet (`ft`) |
| Footing depth | inches (`in`) |
| Column diameter | inches (`in`) |
| Column height | feet (`ft`) |
| Quantity | whole items |
| Waste allowance | percent (`%`) |
| Truck capacity | cubic yards per truckload (`yd³ / truckload`) |
| Material rate | US dollars per cubic yard (`USD / yd³`) |
| Labor rate | US dollars per cubic yard (`USD / yd³`) |
| Delivery charge | US dollars per truckload (`USD / truckload`) |

### Outputs

- Volumes are displayed to two decimal places in cubic yards (`yd³`).
- Waste is displayed as a percentage and in cubic yards.
- Truckloads are displayed as a whole-number truckload count.
- Cost values use US dollars (`USD`) with two decimal places when implemented.

## Calculation Methodology

The implementation and validation plan follow `spec.md`.

### Volume Conversions

- Inches are converted to feet by dividing by 12.
- Cubic feet are converted to cubic yards by dividing by 27, because `27 ft³ = 1 yd³`.
- Calculations retain full precision and round only displayed values.

### Shape Volumes

- **Slab:** `length_ft × width_ft × (thickness_in ÷ 12) ÷ 27 × quantity`
- **Rectangular footing:** `length_ft × width_ft × (depth_in ÷ 12) ÷ 27 × quantity`
- **Cylindrical column:** `π × (diameter_in ÷ 24)² × height_ft ÷ 27 × quantity`

### Project Volumes

- **Base volume:** sum of all shape-entry subtotals before waste.
- **Waste volume:** `base_volume × (waste_percent ÷ 100)`
- **Order volume:** `base_volume + waste_volume`
- **Truckloads:** `ceil(order_volume ÷ truck_capacity)` with a partial final truckload counted as one truckload.

### Planned Cost Methodology

These formulas are specified but are not yet implemented in the repository:

- **Material cost:** `order_volume × material_rate`
- **Labor cost:** `base_volume × labor_rate`
- **Delivery cost:** `truckload_count × delivery_charge`
- **Total cost:** material cost + labor cost + delivery cost

## Running Locally

No framework, package installation, build step, backend, or external service is required.

### Direct Browser

1. Clone or download this repository.
2. Open `index.html` directly in a modern browser.

### Local Static Server

From the repository directory, run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## GitHub Pages Deployment

**Status: Pending until verified.**

Deployment steps remain to be performed and verified after the implementation is complete. The intended platform is a static GitHub Pages site published from this repository and using the existing `index.html` file.

The README should not be used to imply that GitHub Pages is live until the final URL has been confirmed by the team.

## Final Application Screenshots

**Status: Pending final implementation and validation.**

<!-- Add a desktop screenshot after the integrated estimator is complete and validated. -->

<!-- Add a narrow/mobile screenshot after responsive behavior is confirmed. -->

<!-- Add a screenshot of a completed combined estimate after cost and final validation work is complete. -->

## Project Structure

```text
concrete_estimator/
├── AGENTS.md
├── README.md
├── index.html
├── prompt-logs/
│   ├── Cooper Gatens.md
│   └── Dallin Tadje.md
├── prompts.md
└── spec.md
```

`index.html` contains the complete static page markup, existing BYU-inspired styles, and client-side volume/waste/truckload logic. `spec.md` is the source of truth for requirements and validation cases.

## AI-Assisted Development

The team uses AI-assisted development and maintains one individual Markdown prompt log per team member. These logs record user prompts, work summaries, changed files, and validation outcomes.

- Shared historical prompts remain in `prompts.md`.
- Team member logs are stored in `prompt-logs/`.
- Dallin's log filename follows the exact Git identity: `Dallin Tadje.md`.
