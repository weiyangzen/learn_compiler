# Research: sources/llvm-project/llvm/lib/Target/VE/VECallingConv.td

Source group: `group-006599-7c8a439820bd`
Grouped report: `Docs/researches/groups/group-006599-7c8a439820bd_research.md`

## `sources/llvm-project/llvm/lib/Target/VE/VECallingConv.td`
Purpose: declarative VE ABI calling-convention rules for arguments, returns, fastcc vector passing, and callee-saved register sets.

Important symbols/configuration:
- `CC_VE_C_Stack`: stack-only fallback, with `f128` forced to 16-byte aligned stack units.
- `CC_VE_C`: standard ABI v2.1; promotes small ints to `i64`, bitcasts `f32` to padded `i64`, uses `SX0..SX7` for scalar args, `Q0..Q3` with shadows for `f128`.
- `CC_VE2`: vararg/non-prototyped calls passed via stack.
- `RetCC_VE_C`: matching return rules.
- `CC_VE_Fast` / `RetCC_VE_Fast`: vector/mask registers (`V0..V7`, `VM1..VM7`, `VMP1..VMP3`) for fastcc, delegate scalars to standard CC.
- Callee-saved sets: `CSR`, `CSR_NoRegs`, `CSR_preserve_all`.

Dependencies/integration:
- Consumed by generated calling-convention code included from `VEGenCallingConv.inc`, and by lowering in `VEISelLowering.cpp`.

Risks/study notes:
- `f32` ABI packing into high 32 bits of an `i64` is non-obvious and mirrored manually in lowering code.
- Shadow-register choices for `f128` are deliberate to avoid allocator behavior noted in comments.
- Fastcc vector ABI is backend-specific and partly conditional by comment only (`TODO` for packed mode).
