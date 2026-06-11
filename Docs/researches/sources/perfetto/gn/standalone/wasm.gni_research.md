# Research: sources/perfetto/gn/standalone/wasm.gni

Source group: `group-007461-f2770256ffd7`
Grouped report: `Docs/researches/groups/group-007461-f2770256ffd7_research.md`

## `sources/perfetto/gn/standalone/wasm.gni`
- Standalone WASM template wrapping Emscripten builds. It configures environment/filesystem exposure, debug vs optimized linker flags, optional JS libraries, `.js` executable emission, dummy `.wasm` action outputs, and a copied `.d.ts`.
- Integration relies on `wasm_toolchain`/`wasm_memory64_toolchain` from `wasm_vars.gni` and `toolchain/BUILD.gn`. Risks: many runtime semantics are encoded in linker flags (`FILESYSTEM=0`, `MODULARIZE=1`, closure compilation, memory size), so downstream JS must respect the exported runtime surface.
