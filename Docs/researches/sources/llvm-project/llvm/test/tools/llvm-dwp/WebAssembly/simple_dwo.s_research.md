# Research: sources/llvm-project/llvm/test/tools/llvm-dwp/WebAssembly/simple_dwo.s

Source group: `group-007001-f288afa34306`
Grouped report: `Docs/researches/groups/group-007001-f288afa34306_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-dwp/WebAssembly/simple_dwo.s`
Purpose: smoke test that `llvm-dwp` preserves the WebAssembly file format when packing a `.dwo`. Important bits: `llvm-mc` with `wasm32-unknown-unknown`, `-split-dwarf-file`, then `llvm-dwp`, then `llvm-dwarfdump -v` checked for `file format WASM`. Dependencies/integration: pure end-to-end toolchain check, no actual debug payload required. Risks/study notes: intentionally empty source; all value is in object-format propagation.
