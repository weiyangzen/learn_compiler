# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtb-diagnostics.s

Source group: `group-006735-ff3f3e0459c3`
Grouped report: `Docs/researches/groups/group-006735-ff3f3e0459c3_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/sxtb-diagnostics.s`
Negative test for predicated sign-extend-byte `sxtb`, checking matched element widths, required predicate suffixes, unsupported destination width `.b`, and restricted predicate `p0..p7`. This is a concise parser/semantic guard for a family where legality is determined almost entirely by width selection and predication syntax.
