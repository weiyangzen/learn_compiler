# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/fmops-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmops-diagnostics.s`
Negative counterpart for `fmops`, structurally identical to `fmopa-diagnostics.s` but for the sibling mnemonic. It validates widening/non-widening operand rules, tile ranges, restricted predicates, `/m` qualifiers, and source widths. Integration role is semantic parity checking between the two floating matrix-op mnemonics.
