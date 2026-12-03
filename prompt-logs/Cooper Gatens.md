# Cooper Gatens — Prompt Log

## Entry — 2026-12-03

- **Date and time:** 2026-12-03 12:42:12 -07:00
- **Complete verbatim user prompt:**

  > Pull the latest changes from GitHub and read AGENTS.md, spec.md, and prompts.md.
  >
  > The updated CCE 270 final project instructions require individual prompt logs instead of one shared prompt log.
  >
  > Update AGENTS.md to require that each team member maintain their own Markdown file inside a prompt-logs/ directory, using their Git identity to determine their filename.
  >
  > Each prompt log entry must include:
  >
  > - Date and time
  > - Complete verbatim user prompt
  > - Summary of work performed
  > - Files changed
  >
  > Create my individual prompt log and preserve the existing prompts.md as a historical record. Do not invent any historical prompts or timestamps.
  >
  > Preserve all other team rules, including building one feature at a time, running validation after each change, and committing and pushing successful changes.
  >
  > Do not write any application code yet. Commit and push these documentation changes.
- **Summary of work performed:** Updated `AGENTS.md` to require Git-identity-based individual prompt logs and preserve `prompts.md` as a historical record. Created this individual log without adding or inventing historical entries. No application code was written.
- **Files changed:** `AGENTS.md`; `prompt-logs/Cooper Gatens.md`
- **Worked:** Yes. The documentation changes passed `git diff --check`.

## Entry — 2026-12-03

- **Date and time:** 2026-12-03 12:52:14 -07:00
- **Complete verbatim user prompt:**

  > Pull the latest changes from GitHub and read AGENTS.md and spec.md.
  >
  > Create the user interface for the Concrete Estimator in a single index.html file.
  >
  > Follow the specification and include:
  >
  > - A professional, responsive, construction-themed design.
  > - Input sections for slabs, rectangular footings, and cylindrical columns.
  > - Buttons to add and remove concrete elements.
  > - Clearly labeled dimensions, quantities, and units.
  > - Input fields for waste percentage, truck capacity, material cost, labor cost, and delivery cost.
  > - A Calculate button.
  > - A results area with placeholders for concrete quantities, truckloads, and cost breakdowns.
  > Only implement the interface and the functionality needed to add and remove input rows. Do not implement the concrete volume, waste, truckload, or cost calculations yet.
  >
  > Test the interface and identify which validation cases cannot yet be run because calculations are not implemented.
  >
  > Follow AGENTS.md, update my individual prompt log with the complete verbatim prompt and test results, commit, and push the changes.
- **Summary of work performed:** Created a responsive construction-themed estimator interface in `index.html` with labeled shape inputs, estimate settings, summary placeholders, and add/remove row controls. Kept the Calculate button disabled and did not implement calculations or validation.
- **Files changed:** `index.html`; `prompt-logs/Cooper Gatens.md`
- **Test results:** Browser checks passed for page load, add/remove and empty-state behavior for slabs, footings, and columns, focus handling, required settings, placeholder outputs, and no horizontal overflow at viewport widths of 320 px, 360 px, 390 px, 768 px, and 1280 px. Calculation cases 1–6, all calculation property checks, and invalid-input case 7 cannot yet be run because calculation and validation behavior is not implemented.
- **Worked:** Yes for the requested interface and row interactions. Calculation and input-validation checks remain unimplemented as requested.
