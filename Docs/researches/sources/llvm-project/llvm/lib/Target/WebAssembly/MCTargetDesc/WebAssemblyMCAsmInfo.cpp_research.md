# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCAsmInfo.cpp

Source group: `group-006603-1fdfac4f3f63`
Grouped report: `Docs/researches/groups/group-006603-1fdfac4f3f63_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/MCTargetDesc/WebAssemblyMCAsmInfo.cpp`
- Purpose: configures Wasm assembly syntax and assembler properties.
- Important configuration: sets pointer size from triple, uses `.skip` as zero directive, `.int8/.int16/.int32/.int64` data directives, log2-style alignments, debug-info support, no exception personality format, and installs `@TYPEINDEX/@TBREL/@MBREL/@TLSREL/@GOT/...` specifiers.
- Integration/risk/study notes: `MaxInstLength` is explicitly left unresolved in a TODO.
