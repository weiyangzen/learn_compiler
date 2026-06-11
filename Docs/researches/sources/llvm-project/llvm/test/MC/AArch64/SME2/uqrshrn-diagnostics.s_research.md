# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/uqrshrn-diagnostics.s

Source group: `group-006725-58fb550941fc`
Grouped report: `Docs/researches/groups/group-006725-58fb550941fc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/uqrshrn-diagnostics.s`
Diagnostic coverage for `uqrshrn`, structurally similar to `uqrshr-diagnostics.s` but for the narrowing mnemonic. It validates list size/alignment, immediate upper bounds, and invalid destination width usage. The exact checked messages matter because these diagnostics are shared user-facing assembler behavior. Study note: the file implies `uqrshrn` supports only the narrowing list families shown in the positive file.
