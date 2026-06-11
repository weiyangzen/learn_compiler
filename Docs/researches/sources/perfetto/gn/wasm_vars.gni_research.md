# Research: sources/perfetto/gn/wasm_vars.gni

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/wasm_vars.gni`
- Declares canonical toolchain labels for 32-bit and memory64 WASM and derives `is_wasm`, `is_wasm_memory32`, and `is_wasm_memory64` from `current_toolchain`.
- This is small but foundational: many GN files branch on these booleans. Risk is mostly conceptual, since toolchain identity rather than target OS drives the WASM mode.
