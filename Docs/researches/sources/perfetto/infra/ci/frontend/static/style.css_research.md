# Research: sources/perfetto/infra/ci/frontend/static/style.css

Source group: `group-007467-fd3bb2573b28`
Grouped report: `Docs/researches/groups/group-007467-fd3bb2573b28_research.md`

## `sources/perfetto/infra/ci/frontend/static/style.css`
Purpose: styling for the CI dashboard.

- Establishes a fixed-height header/nav layout and scrollable main content.
- Styles the CL/job tables, status colors, expandable rows, nested patchset rows, and log dropdown.
- Uses the Source Sans Pro font and a green/red/gray status palette.
- Integration role: presentation layer matched to the DOM structure in `script.js`.
- Study note: selectors assume specific generated classes like `.workflow.in_progress`, `.closed`, `.offline`, and `.expand.expanded`.
