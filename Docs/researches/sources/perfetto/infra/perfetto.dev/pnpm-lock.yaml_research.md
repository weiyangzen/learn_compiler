# Research: sources/perfetto/infra/perfetto.dev/pnpm-lock.yaml

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/pnpm-lock.yaml`
- Purpose: pinned dependency graph for the docs site toolchain.
- Important details: top-level packages match `package.json`; transitive tree is large because `mermaid` brings D3, Cytoscape, KaTeX, DOMPurify, and a newer `marked@16`, while the site renderer separately pins `marked@4`.
- Integration role: reproducible Node environment for local and CI docs generation.
- Risks: multiple major versions of the same library are present (`marked`, `commander`, `confbox`, `pkg-types`, `d3-array`, etc.); several deps require newer Node versions than older site scripts suggest, but the manifest does not declare an engine floor.
- Study notes: optional native watcher packages (`@parcel/watcher*`) and Sass watcher support show the toolchain expects reasonably modern Node installs.
