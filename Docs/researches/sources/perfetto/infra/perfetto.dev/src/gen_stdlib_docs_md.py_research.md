# Research: sources/perfetto/infra/perfetto.dev/src/gen_stdlib_docs_md.py

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/src/gen_stdlib_docs_md.py`
- Purpose: generate rich Markdown documentation for the PerfettoSQL standard library from JSON metadata.
- Important symbols/configuration: `INTRODUCTION` injects explanatory markdown plus inline CSS/JS for collapsible modules and tag filters; `_build_dependency_maps()` and `_generate_dependency_graph()` build Mermaid include/dependent graphs; `ModuleMd` renders public views/tables/functions/table functions/macros; `PackageMd` groups modules by package.
- Dependencies: Python stdlib (`argparse`, `json`, `html`, `collections`, typing); input JSON schema must provide packages/modules/artifacts/tags/includes.
- Integration role: docs generator for the SQL stdlib, including interactive filtering and cross-module dependency visualization.
- Risks: `packages.pop('prelude')` assumes a non-empty prelude package exists; filtering only shows modules with public artifacts; inline JS/CSS couples this output to site markdown rendering and Mermaid support.
- Study notes: all prelude modules are merged into one synthetic `prelude` module; `deprecated` and `common` packages are intentionally suppressed.
