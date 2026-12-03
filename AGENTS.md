# Team Agent Rules

- Read spec.md before making any changes once it exists.
- Each team member must maintain an individual Markdown prompt log at `prompt-logs/<Git user.name>.md`. Use `git config user.name` to determine the filename, replacing characters that are invalid in filenames with underscores. Do not add new entries to the shared `prompts.md`; preserve it as a historical record.
- After each request, add an entry to your individual prompt log containing:
  - Date and time.
  - The complete, verbatim user prompt.
  - A summary of work performed.
  - Files changed.
  - Whether it worked.
- Pull before starting each work session.
- Commit and push each change after it passes validation.
- Use US customary units.
- Label all numerical outputs with their units.
- Run appropriate validation after every change. Rerun the validation cases in spec.md after every application change.
- Do not write application code until the design is complete.
- Build one feature at a time.
- Do not resolve merge conflicts without team approval.
