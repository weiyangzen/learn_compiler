# Research: sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-mtetc.s

Source group: `group-006749-48671b353749`
Grouped report: `Docs/researches/groups/group-006749-48671b353749_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/armv9.7a-mtetc.s`
- Purpose: positive assembly/disassembly test for `FEAT_MTETC` cache maintenance instructions.
- Important symbols/configuration: `dc zgbva, x0` and `dc gbva, x0`; `CHECK-UNKNOWN` expects generic `sys` decode without the feature, and `CHECK-ERROR` expects feature gating failure when assembling without `+mtetc`.
- Dependencies: `-mattr=+mtetc` for assembly/disassembly, fallback disassembly without the feature, and round-trip check.
- Integration role: binds the named `dc` aliases to their raw `sys` encodings and validates gating.
- Risks/study notes: only two ops are covered; operand-width/register-class edge cases are delegated to the diagnostics companion test.
