# Research: sources/perfetto/gn/wasm.gni

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/wasm.gni`
- Front-door WASM template selector: standalone imports the real standalone `wasm.gni`; non-standalone defines a dummy `wasm_lib` template to suppress GN warnings.
- Integration decouples shared build files from standalone-only WASM machinery. Study note: in non-standalone builds, `wasm_lib` does not produce a true WASM artifact.
