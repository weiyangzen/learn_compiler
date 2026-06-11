# Research: sources/llvm-project/llvm/test/MC/AArch64/SME/fmopa-diagnostics.s

Source group: `group-006712-011eff3faa1b`
Grouped report: `Docs/researches/groups/group-006712-011eff3faa1b_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME/fmopa-diagnostics.s`
Large negative suite for `fmopa`, covering widening and non-widening forms, tile-range rules (`za0-za3` for `.s`, `za0-za7` for `.d`), restricted predicates, required `/m` qualifiers, and legal source element widths (`.h/.s/.d` depending on form). It is the semantic specification for one of SME’s core matrix FP instructions. Integration role is broad parser/validator coverage; risk is high because many closely related form families share the mnemonic.
