# Research: sources/llvm-project/llvm/test/MC/ARM/basic-arm-instructions.s

Source group: `group-006903-a84790245c15`
Grouped report: `Docs/researches/groups/group-006903-a84790245c15_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/basic-arm-instructions.s`
Purpose: large canonical A32 assembler regression corpus covering core ARM integer, system, coprocessor, synchronization, saturation, SIMD-ish packed arithmetic, addressing, aliases, fixups, and endian-sensitive output. Important symbols/config: `_func`, many local labels, `armv7-apple-darwin` and big-endian `armebv7`, `-show-encoding`, fixup annotations, aliases (`push/pop`, `adr`, GNU forms), and exhaustive `CHECK` expectations; dependencies/integration: this is the central parser/printer/encoder/fixup smoke suite for ARM MC; risks/study notes: it is broad rather than isolated, so failures can be noisy, but it is the best single file for studying assembler canonicalization rules, immediate encoding normalization, condition-code printing, and binary-facing fixup behavior.
