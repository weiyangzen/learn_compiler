# Research: sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincp-diagnostics.s

Source group: `group-006736-7fc6dee2d270`
Grouped report: `Docs/researches/groups/group-006736-7fc6dee2d270_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SVE/uqincp-diagnostics.s`
Negative test for `uqincp` focusing on result-register class errors, invalid predicate operand forms, illegal extra operands, and predicated-MOVPRFX hazards. It is a good reference for predicate register syntax rules (`p0.b/h/s/d` accepted in context, plain `p0`, `/z`, `/m`, or `.q` rejected where not allowed).
