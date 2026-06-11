# Research: sources/llvm-project/llvm/test/MC/ARM/arm11-hint-instr.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/arm11-hint-instr.s`
Purpose: checks availability and encoding of ARM11-era hint instructions (`yield/wfe/wfi/sev/clrex`) across ARMv6, ARMv6K/v6T2, Thumb, and v6M. Important config: multiple triples, split stdout/stderr into temp files, and different `CHECK-*` prefixes for encoding vs diagnostic behavior; integration role: instruction feature gating by architecture level and mode; risks/study notes: `clrex` is especially nuanced because it is ARM-mode or v7-dependent in some paths.
