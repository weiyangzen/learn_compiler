# Research: sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-atomic.s

Source group: `group-006745-d0abbcdc5857`
Grouped report: `Docs/researches/groups/group-006745-d0abbcdc5857_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv8.1a-atomic.s`
- Purpose: broad encoding and diagnostic suite for ARMv8.1-A LSE atomics: `CAS*`, `LD<op>`, `ST<op>` aliases, `SWP*`, and `CASP`.
- Important symbols/config: runs with `-mattr=+v8.1a -show-encoding`; positive checks span 8/16/32/64-bit forms and acquire/release variants; negative checks cover wrong base register class, mismatched operand widths, forbidden `xzr` base, and `casp` even/odd pair rules.
- Dependencies: LSE instruction matcher, register-pair validation logic, alias lowering for `stadd`/`stclr`-style mnemonics, and exact diagnostic wording.
- Integration role: central regression coverage for the MC layer’s v8.1 atomic instruction support.
- Risks: formatting-sensitive, and alias coverage is encoding-focused rather than semantic; no feature-disable path here.
- Study notes: the `casp` block is especially valuable because it tests structural register-pair constraints, not just opcode encoding.
