# Concrete Estimator

**Live application:** [https://cplbobweir.github.io/concrete_estimator/](https://cplbobweir.github.io/concrete_estimator/)

**Team:** Two Guys, a Guy, and a Dream
**Course:** Brigham Young University | CCE 270 | Final Project

## Project Overview

Concrete Estimator is a single-page preliminary construction estimating application for small projects containing multiple rectangular slabs, rectangular footings, and cylindrical columns. It calculates concrete quantities, waste allowance, truckloads, material cost, labor cost, delivery cost, and total estimated cost.

This is an independent CCE 270 student project. It is not an official Brigham Young University product or endorsement and does not replace professional engineering or supplier quotations.

## Team and Contributions

- **Cooper Gatens:** Repository setup, specification, prompt-log structure, responsive interface foundation, concrete volume calculations, waste calculations, truckload calculations, and BYU-inspired branding.
- **Jaxon Butterfield:** Material, labor, and delivery cost calculations, input-validation improvements, and Stage 7 validation testing.
- **Dallin Tadje:** README and GitHub Pages documentation, Stage 8 appearance improvements, manual Chrome validation, screenshot preparation, and final project documentation.

The application preserves the team name **Two Guys, a Guy, and a Dream**, BYU-inspired navy (`#002E5D`) and royal-blue (`#0062B8`) branding, white, and light-gray surfaces.

## Implemented Features

- Multiple named or unnamed entries for:
  - Rectangular slabs
  - Rectangular footings
  - Cylindrical columns
- Positive dimensions, positive whole-number quantities, and optional entry names.
- Waste allowance, truck capacity, material rate, labor rate, and delivery-charge settings.
- Slab, footing, and column volume calculations using full internal precision.
- Quantity-adjusted item volumes and shape-entry subtotals.
- Combined base volume, waste volume, and adjusted order volume.
- Truckload counts rounded up to the next whole truckload.
- Material, labor, delivery, and total estimated costs.
- Inline required, finite-number, positive-value, quantity, and nonnegative-cost/rate validation.
- Red invalid-field borders, clear inline error messages, focus management, and stale-result clearing.
- Responsive desktop and mobile layout, visible keyboard focus, construction-inspired visual details, and reduced-motion support.
- Static one-page application with no framework, build step, backend, external service, persistence, printing, or exporting.

## Live Application Screenshots

### Desktop estimate and summary

![Live desktop view showing the slab estimate, waste, truckloads, and the $577.78 USD total estimate](screenshots/live-desktop-estimate.png)

### Desktop application overview

![Live desktop overview showing the Concrete Estimator header, project inputs, and BYU-branded interface](screenshots/live-desktop-overview.png)

## Using the Estimator

1. Open the [live application](https://cplbobweir.github.io/concrete_estimator/) or open `index.html` locally.
2. Add each slab, rectangular footing, or cylindrical column needed for the project.
3. Enter the entry name if desired, plus the required dimensions and positive whole-number quantity.
4. Enter the waste allowance, truck capacity, material rate, labor rate, and delivery charge.
5. Select **Calculate**.
6. Review the shape and item volumes, base volume, waste, order volume, truckloads, cost breakdown, and total estimate.

After an input changes, the previous results are cleared or withheld until the user calculates again. Any missing or invalid required input is highlighted and blocks a valid-looking estimate.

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

### Displayed Outputs

- Concrete volumes: cubic yards (`yd³`) to two decimal places.
- Waste: percentage and cubic yards (`yd³`) to two decimal places.
- Truckloads: whole-number truckloads.
- Material, labor, delivery, and total costs: US dollars (`USD`) to two decimal places.

## Calculation Methodology

The implementation follows `spec.md`. Inches are converted to feet by dividing by 12, and cubic feet are converted to cubic yards by dividing by 27.

### Shape Volume

- Slab: `length_ft × width_ft × (thickness_in ÷ 12) ÷ 27 × quantity`
- Rectangular footing: `length_ft × width_ft × (depth_in ÷ 12) ÷ 27 × quantity`
- Cylindrical column: `π × (diameter_in ÷ 24)² × height_ft ÷ 27 × quantity`

### Project Volume and Cost

- Base volume: sum of all quantity-adjusted shape-entry volumes before waste.
- Waste volume: `base_volume × (waste_percent ÷ 100)`
- Order volume: `base_volume + waste_volume`
- Truckloads: `ceil(order_volume ÷ truck_capacity)`
- Material cost: `order_volume × material_rate`
- Labor cost: `base_volume × labor_rate`
- Delivery cost: `truckload_count × delivery_charge`
- Total cost: material cost + labor cost + delivery cost

The application maintains full precision during calculations and rounds only displayed values. The specification's displayed total can differ by `$0.01 USD` from the sum of separately rounded line items because the total is rounded from the unrounded costs.

## Running Locally

No framework, package installation, build step, backend, or external service is required.

### Direct Browser

Open `index.html` directly in a modern browser.

### Local Static Server

From the repository directory, run:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## GitHub Pages Deployment

**Status:** Verified live.

The project is hosted at [https://cplbobweir.github.io/concrete_estimator/](https://cplbobweir.github.io/concrete_estimator/). GitHub Pages serves the repository's `main` branch at the repository root. The live site returned HTTP `200` during documentation verification.

Deployment and later documentation updates require the team to keep `main` synchronized with the approved pull request and verify the live URL after each release.

## Deployment and Validation Results

### Verified live application test

On December 7, 2026, the published application was manually tested in Chrome with:

- Slab: `12 ft × 10 ft × 6 in`
- Quantity: `1`
- Waste: `10%`
- Truck capacity: `10 yd³ / truckload`
- Material rate: `$150.00 USD / yd³`
- Labor rate: `$50.00 USD / yd³`
- Delivery charge: `$100.00 USD / truckload`

The live application returned:

- Base volume: `2.22 yd³`
- Waste volume: `0.22 yd³`
- Order volume: `2.44 yd³`
- Truckloads: `1 truckload`
- Material cost: `$366.67 USD`
- Labor cost: `$111.11 USD`
- Delivery cost: `$100.00 USD`
- Total estimate: `$577.78 USD`

The tested live page also showed that a negative slab length is rejected and stale results are cleared.

### Test Coverage and Limitations

- Jaxon's Stage 7 documentation reports all seven specification cases passing, with manual examples and automated browser checks.
- Dallin's Stage 8 manual Chrome review covered desktop and a `400 × 660 px` mobile viewport, unused-entry removal, the `$577.78 USD` example, invalid negative input, and stale-result clearing.
- Full tablet testing, complete mobile interaction testing, browser automation for every case, and actual screen-reader testing remain unperformed.
- The cost-overflow guard and actual screen-reader behavior have documented limitations rather than verified full coverage.
- The `$0.01 USD` displayed-total versus rounded-line-item discrepancy remains a documented specification/rounding-policy point.

## Sources and External Resources

No API, external dataset, package, framework, or live pricing service is used by the application.

The geometry and unit-conversion rules are documented in `spec.md` and draw on:

- [Math Is Fun: Volume](https://www.mathsisfun.com/geometry/volume.html)
- [Math Is Fun: Cylinder](https://www.mathsisfun.com/geometry/cylinder.html)
- [NIST Guide to the SI, Appendix B.8](https://www.nist.gov/pml/special-publication-811/nist-guide-si-appendix-b-conversion-factors/nist-guide-si-appendix-b8)

Waste, truckload, labor-cost, and delivery-charge rules are project-specific business rules specified in `spec.md`, not external data sources.

## Assignment Documentation Status

The repository contains the final specification and validation plan, implementation, individual prompt logs, README, live deployment, screenshots, and team-contribution records required for the CCE 270 submission.

The complete official rubric was not available as a file in this repository. The final review therefore does not assign unverified rubric points or claim presentation attendance. Repository-readiness checks cover the rubric areas that can be verified from project files and documented testing:

- Working application and final-spec implementation
- Concrete-estimator usefulness and required-purpose documentation
- Final specification and validation plan
- Documented Stage 7 and live December 7, 2026 validation evidence
- README description, intended users, usage, screenshots, local-running instructions, and live link
- Complete individual prompt logs
- Individual commits and prompt histories
- Team-contribution report
- Live GitHub Pages deployment
- Stage 8 polish and TA wow-factor presentation styling

Presentation attendance, live-demo delivery, the final official point award, and actual screen-reader/browser-automation coverage were not verified and are not claimed in the repository.

## Project Structure

```text
concrete_estimator/
├── AGENTS.md
├── README.md
├── index.html
├── prompt-logs/
│   ├── Cooper Gatens.md
│   ├── Dallin Tadje.md
│   └── Jaxon Butterfield.md
├── prompts.md
├── screenshots/
│   ├── live-desktop-estimate.png
│   └── live-desktop-overview.png
└── spec.md
```

`index.html` contains the complete static markup, styling, and client-side calculations. `spec.md` is the source of truth for requirements and hand-worked validation cases.

## AI-Assisted Development

The team used AI-assisted development and maintains individual Markdown prompt logs in `prompt-logs/`. The logs record prompts, summaries, changed files, and validation outcomes.

- Shared historical prompts remain in `prompts.md`.
- Team member logs preserve individual work records.
- Dallin's log filename follows the Git identity `Dallin Tadje.md`.
