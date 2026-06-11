# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/lto/BUILD.gn

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/tools/lto/BUILD.gn`
Creates shared library `lto` with `output_name = "LTO"` and symbol exports driven by `symbol_exports("exports")` from `lto.exports`. macOS adds compatibility/current-version, install-name, and rpath linker flags. Risk/study: this is ABI-sensitive packaging; export file and platform ldflags are the critical compatibility points.
