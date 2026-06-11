# Research: sources/llvm-project/llvm/utils/gn/secondary/llvm/triples.gni

Source group: `group-007290-0aec4a077889`
Grouped report: `Docs/researches/groups/group-007290-0aec4a077889_research.md`

## `sources/llvm-project/llvm/utils/gn/secondary/llvm/triples.gni`
Computes `llvm_current_triple` from `current_cpu/current_os`, asserts on unsupported combinations, then exposes `llvm_target_triple` via `declare_args()`. Important symbols are explicit triples for x86/x64/arm/arm64/ppc64 plus Android API suffixes. Risk/study: unsupported host combos hard-fail GN generation; triple defaults are centralized here.
