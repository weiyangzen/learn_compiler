# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrCMovSetCC.td

Source group: `group-006621-ccd28b89b71d`
Grouped report: `Docs/researches/groups/group-006621-ccd28b89b71d_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrCMovSetCC.td`

Purpose: defines conditional move, conditional-load/store move (`cfcmov` family), `setcc`/`setzucc`, and related selection patterns for condition-code-driven scalar operations.

Important symbols/configuration:
- `Cmov` multiclass emits normal register/memory CMOV forms, including NDD variants via the `ndd` parameter.
- `Cfcmov` multiclass defines “conditional false/zero-source move” style instructions for register, memory, and memory-destination forms, gated by `HasCMOV`, `HasCF`, and 64-bit mode.
- `inv_cond_XFORM` computes the opposite branch condition and is used to swap load operands while preserving semantics.
- `SETCCr`, `SETCCm`, `SETZUCCr`, `SETZUCCm`, `SETCCr_EVEX`, `SETCCm_EVEX` model legacy and EVEX-promoted setcc families.
- `SALC` is included as an undocumented instruction with explicit `AL`/`EFLAGS` behavior.

Dependencies/integration:
- Depends on X86-specific SDNodes like `X86cmov`, `X86setcc`, `X86cload`, `X86cstore`, plus shared instruction templates (`ITy`, `I`) and scheduling classes (`WriteCMOV`, `WriteSETCC`).
- Integrates with instruction selection through direct `Pat` rules for folded loads, inverted conditions, and `cfcmov` lowering from generalized conditional move/load/store nodes.
- `X86InstrAsmAlias.td` later exposes many of these definitions under textual aliases.

Risks:
- Correct condition inversion is critical; the load-folding patterns rely on `inv_cond_XFORM` being exact.
- `ForceDisassemble`/`isCodeGenOnly` combinations indicate these records serve backend codegen and decoder stability needs simultaneously, which can complicate maintenance.
- Legacy vs EVEX `setcc` preference is controlled by predicates such as `PreferLegacySetCC` and `PreferNoLegacySetCC`; changing predicate policy can alter emitted encodings broadly.

Study notes:
- Separate the concepts: `cmov` preserves one of two data values, `cfcmov` specializes a zero/conditional-load/store pattern, and `setcc` materializes a boolean byte.
- The operand-swapped folded-load patterns are the most important non-obvious logic in the file.
- This file is the condition-code counterpart to the broader arithmetic machinery in `X86InstrArithmetic.td`.
