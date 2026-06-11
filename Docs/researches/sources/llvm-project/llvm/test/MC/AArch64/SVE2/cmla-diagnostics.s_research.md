# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE2/cmla-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE2/cmla-diagnostics.s`
Negative diagnostics for complex multiply-accumulate, checking valid width pairings, restricted indexed-vector registers, lane bounds, rotation domain, and predicated-MOVPRFX hazards. Like `cdot-diagnostics.s`, it is a dense parser/validator regression test rather than a simple opcode check.
