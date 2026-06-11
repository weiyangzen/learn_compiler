# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/zip-diagnostics.s

Source group: `group-006726-6f49a8a15820`
Grouped report: `Docs/researches/groups/group-006726-6f49a8a15820_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/zip-diagnostics.s`
Negative parser coverage for SME2 `zip`. Like `uzp-diagnostics.s`, it validates list arity, alignment, consecutive-register requirements, and matching element types, but also distinguishes 2-vector and 4-vector destination-list expectations by mnemonic form. Study note: the final two cases are useful because they show the parser differentiates “wrong start alignment” from generic invalid-list failures.
