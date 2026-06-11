# Research: sources/llvm-project/llvm/test/MC/AArch64/arm64-fp-encoding.s

Source group: `group-006744-39a9a56cdbbc`
Grouped report: `Docs/researches/groups/group-006744-39a9a56cdbbc_research.md`

## `sources/llvm-project/llvm/test/MC/AArch64/arm64-fp-encoding.s`
- Purpose: extensive encoding and feature-gating test for scalar FP/FP16 instructions, conversions, moves, rounding, compares, and scalar narrowing helpers.
- Important symbols/configuration: `RUN` checks both failure without `fullfp16` and success with `-mattr=neon,v8.2a,fullfp16`; `foo:` covers arithmetic, fused ops, comparisons, conditional select, many int/FP conversions with optional scale, `fmov` register/immediate/lane forms, rounding ops, and `sqxtn/sqxtun/uqxtn`.
- Dependencies/integration role: validates feature predicates, opcode encoding, immediate canonicalization, scalar lane move aliases, and half-precision enablement in the MC layer.
- Risks: printer wording and feature-diagnostic text are both asserted; FP16 and non-FP16 paths coexist, so backend changes can create widespread churn.
- Study notes: best file for understanding exactly which scalar half-precision instructions require `fullfp16` and how LLVM canonicalizes `fmov` zero/immediate forms.
