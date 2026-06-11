# Research: sources/llvm-project/llvm/test/MC/AArch64/SME2/suvdot.s

Source group: `group-006723-cd9b4ba0cad6`
Grouped report: `Docs/researches/groups/group-006723-cd9b4ba0cad6_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/SME2/suvdot.s`
- Purpose: positive encoding/disassembly coverage for `suvdot`.
- Important symbols/config: standard SME2 MC harness with `CHECK-INST`/`CHECK-ENCODING`; optional omission of explicit `vgx4` is normalized back into printed assembly.
- Visible instruction space: only `za.s[...]` forms are shown, always with four `.b` source vectors and a byte lane-indexed third operand; multiple tile offsets and register combinations are enumerated.
- Dependencies/integration: exercises opcode encoding, disassembler, canonical printer, feature gating, and raw-encoding round-trip.
- Risks: printer spelling changes or lane-format changes would break many checks; only `.s` accumulation form is present.
- Study notes: compare with `svdot.s` to see the same structural operand model but different signedness semantics and opcode fields.
