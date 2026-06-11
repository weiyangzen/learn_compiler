# Research: sources/llvm-project/llvm/tools/llvm-lto2/CMakeLists.txt

Source group: `group-007205-f658d4158197`
Grouped report: `Docs/researches/groups/group-007205-f658d4158197_research.md`

## `sources/llvm-project/llvm/tools/llvm-lto2/CMakeLists.txt`
- Purpose: build recipe for `llvm-lto2`.
- Important symbols/config: links all target codegen/parser/info libs plus `BitReader`, `CodeGen`, `Core`, `Linker`, `LTO`, `MC`, `Object`, `Passes`, `Plugins`, `Support`, `TargetParser`; depends on `intrinsics_gen`; exports executable symbols for plugins.
- Dependencies: new LTO API plus pass-plugin loading support.
- Integration role: builds the resolution-based LTO harness and ensures plugin-visible symbols are exported.
- Risks: forgetting `export_executable_symbols_for_plugins` would break pass plugin loading on platforms that need explicit export.
- Study notes: compared with `llvm-lto`, this target is wired for the newer `llvm::lto::LTO` interface and pass plugin experiments.
