# Research: sources/llvm-project/llvm/test/MC/ARM/bfloat16-a32-errors.s

Source group: `group-006904-9940c102c07f`
Grouped report: `Docs/researches/groups/group-006904-9940c102c07f_research.md`

## `sources/llvm-project/llvm/test/MC/ARM/bfloat16-a32-errors.s`
- Purpose: negative A32 tests for BF16 instructions when BF16 and/or NEON features are missing.
- Important symbols/config: `RUN` lines cover `-mattr=+bf16,-neon`, `-mattr=-bf16`, and default `arm`; instructions include `vdot.bf16`, `vmmla.bf16`, vector/scalar `vcvt*.bf16.f32`; check prefixes split `NOBF16`, `NONEON`, and shared `ALL`.
- Dependencies/integration: exercises ARM feature predicates in the assembler and ensures distinct diagnostics for missing BF16 versus missing NEON support.
- Risks/study notes: later scalar conditional converts (`vcvtbeq`, `vcvttne`) are checked only under `ALL`, showing they diagnose as BF16-gated even when vector instructions additionally require NEON.
