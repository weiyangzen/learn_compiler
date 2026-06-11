# Research: sources/llvm-project/llvm/test/MC/ARM/mve-vcmp.s

Source group: `group-006907-a657d6f9b833`
Grouped report: `Docs/researches/groups/group-006907-a657d6f9b833_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/mve-vcmp.s`
Purpose: validates MVE compare instruction encoding and condition-code checking across FP (`vcmp.f16/f32`), sign-independent integer (`vcmp.i*`), signed (`vcmp.s*`), unsigned (`vcmp.u*`), scalar-zero/GPR forms, VPT-suffixed compare aliases, and scalar FP `VCMP/VCMPE` disambiguation. Dependencies/integration: it uses both MVE and MVE-FP assembler modes and is especially important for semantic diagnostics, because allowed condition codes differ by operand type; the biggest risk is alias/encoding ambiguity where VPT suffixes and scalar FP legacy instructions share encodings but must remain distinct in parsing and printing.
