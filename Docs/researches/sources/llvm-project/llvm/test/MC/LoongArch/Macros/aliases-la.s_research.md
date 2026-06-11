# Research: sources/llvm-project/llvm/test/MC/LoongArch/Macros/aliases-la.s

Source group: `group-006916-57378d5102f6`
Grouped report: `Docs/researches/groups/group-006916-57378d5102f6_research.md`

## `sources/llvm-project/llvm/test/MC/LoongArch/Macros/aliases-la.s`
Purpose: regression test for `la`, `la.global`, and `la.local` macro expansion under `+/-relax`, `+la-global-with-pcrel`, `+la-global-with-abs`, and `+la-local-with-abs`. Key checks are the emitted instruction sequences and relocation pairs for small vs large symbol forms, including GOT, PC-relative, absolute, and `R_LARCH_RELAX` tagging. Dependencies: `llvm-mc`, `llvm-readobj`, `FileCheck`. Role: locks MC macro lowering against feature bits that materially change ABI-visible relocations; risk/study note: coverage is strong for expansion shape but still sample-based, so new feature interactions or register constraints would need separate tests.
