# Research: sources/perfetto/infra/perfetto.dev/package.json

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/package.json`
- Purpose: npm manifest for the `perfetto.dev` site tooling.
- Important dependencies: runtime `mermaid`, `sass`, `yargs`; dev-time `argparse`, `ejs`, `fs-extra`, `highlight.js`, `marked`, `node-watch`, `protobufjs`.
- Integration role: supports markdown rendering, template expansion, proto/SQL/reference generation, asset compilation, and optional diagram rendering.
- Risks: no `scripts` or `engines` field, so build entrypoints live outside npm conventions; `main: "main.js"` appears unused in the visible subset.
- Study notes: both `argparse` and `yargs` are used in different scripts.
