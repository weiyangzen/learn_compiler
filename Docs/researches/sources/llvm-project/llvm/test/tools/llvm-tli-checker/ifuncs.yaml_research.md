# Research: sources/llvm-project/llvm/test/tools/llvm-tli-checker/ifuncs.yaml

Source group: `group-007190-8eb03835dac4`
Grouped report: `Docs/researches/groups/group-007190-8eb03835dac4_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-tli-checker/ifuncs.yaml`
Purpose: verifies `llvm-tli-checker` recognizes GNU ifunc exports as satisfying TargetLibraryInfo availability. Important symbols/config are a FreeBSD ELF DSO, dynamic symbol `stpncpy` with type `STT_GNU_IFUNC`, and a `.rela.plt` `R_X86_64_JUMP_SLOT` relocation. Dependencies are `yaml2obj` and ifunc-aware symbol scanning in `llvm-tli-checker`. Integration role is ABI/tooling coverage for non-`STT_FUNC` callable symbols; risk is undercounting if ifuncs are treated as unsupported symbol kinds.
