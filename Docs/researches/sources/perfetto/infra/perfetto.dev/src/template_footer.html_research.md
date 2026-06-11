# Research: sources/perfetto/infra/perfetto.dev/src/template_footer.html

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/template_footer.html`
- Purpose: shared footer partial.
- Important content: docs pages show a license notice block; homepage shows a small link list for CC BY and Privacy.
- Integration role: included by both index and markdown templates; CSS switches presentation based on `.docs`.
- Risks: content is static HTML, so legal text changes require template edits rather than data/config changes.
