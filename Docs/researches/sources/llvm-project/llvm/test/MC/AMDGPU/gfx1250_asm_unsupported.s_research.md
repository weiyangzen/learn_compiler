# Research: sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_unsupported.s

Source group: `group-006804-e0b2054d4877`
Grouped report: `Docs/researches/groups/group-006804-e0b2054d4877_research.md`

## `sources/llvm-project/llvm/test/MC/AMDGPU/gfx1250_asm_unsupported.s`
Purpose: broad negative coverage for instruction families intentionally not supported on GFX1250.

Important symbols/configuration: rejects large classes of ops:
- ordered global atomics,
- dot-product and xf32 MFMA variants,
- LDS-direct/parameter-load and VINTERP,
- export/exp and old wait-event/expcnt/waitcnt,
- ray-tracing DS BVH stack ops,
- sample/bvh counters,
- all TBUFFER and BUFFER_FORMAT forms,
- extensive image load/store/atomic/sample/gather/BVH instructions.

Dependencies: `llvm-mc`/`FileCheck` only; this is a pure gating file.

Integration role: defines the negative surface area of the GFX1250 ISA model. It is important because many of these mnemonics are valid on other AMDGPU targets.

Risks: if target feature masks are too broad, unsupported instruction families may assemble silently. The file is also sensitive to parser aliases, since many rejected mnemonics have multiple spellings.

Study notes: coverage is intentionally wide rather than deep; most checks assert only “instruction not supported on this GPU,” not operand-specific diagnostics.
