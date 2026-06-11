# Research: sources/perfetto/infra/perfetto.dev/cloud_build_entrypoint.sh

Source group: `group-007470-0be6f03702f3`
Grouped report: `Docs/researches/groups/group-007470-0be6f03702f3_research.md`

## `sources/perfetto/infra/perfetto.dev/cloud_build_entrypoint.sh`
- Purpose: Cloud Build shell entrypoint for the docs site.
- Important configuration: runs from `/workspace`, verifies checkout SHA, installs a reduced dependency set with `tools/install-build-deps --ui --filter=nodejs --filter=gn --filter=ninja --filter=pnpm`, then delegates to `infra/perfetto.dev/deploy`.
- Integration role: production CI wrapper around the same toolchain `build.js` expects, but leaves actual build/deploy logic to `deploy`.
- Risks: assumes Cloud Build shallow clone layout and that `deploy` exists and is executable; `set -exu` makes missing env/paths fail hard.
- Study notes: comments explicitly distinguish this site from the Perfetto UI build because no Wasm toolchain is required.
