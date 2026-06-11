# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-x87.s

Source group: `group-007143-b4245c06f036`
Grouped report: `Docs/researches/groups/group-007143-b4245c06f036_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/SapphireRapids/resources-x87.s`

Purpose: a Sapphire Rapids `llvm-mca` regression test focused on legacy x87 FPU instructions, including arithmetic, comparisons, stack motion, conversions, environment/state save-restore, and transcendental operations.

Important configuration/symbols:
- Same `RUN:` shape as the previous file, but the instruction set is x87-specific.
- The check tables again pin `#uOps`, latency, throughput, memory side effects, and port pressure.
- Coverage includes stack-register arithmetic (`fadd`, `fsub`, `fmul`, `fdiv` families), integer conversion forms (`fi*`, `fist*`, `fild*`), environment/control ops (`fldcw`, `fldenv`, `fnstenv`, `fninit`), full-state ops (`frstor`, `fnsave`, `fxsave`, `fxrstor`), and transcendental/complex ops (`f2xm1`, `fcos`, `fsin`, `fsincos`, `fxtract`, `fyl2x`).

Dependencies/integration role:
- Depends on `llvm-mca`’s x87 modeling plus MC parsing/printing and `FileCheck`.
- Provides regression coverage for a legacy but still modeled execution domain that is easy to break when scheduler data is modernized around SSE/AVX.
- The port-pressure tables show whether x87 ops are treated as pure FPU work, load/store hybrids, or heavyweight state-management instructions.

Risks:
- x87 mnemonics and printed aliases are historically quirky; the check output already normalizes `fwait` to `wait`.
- Several state/environment instructions are duplicated in the source (`frstor`, `fnsave` appear twice), so failures can fan out noisily.
- Many instructions are modeled with `100` latency / `0.25` throughput placeholders, suggesting coarse or sentinel-like scheduling rather than highly granular modeling.
- `SPRPortInvalid` pressure is nonzero in this test set, notably around `fsqrt`, which is a sign to treat these numbers as model assertions, not direct hardware measurements.

Study notes:
- Simple x87 stack arithmetic/comparison generally maps to 1 uOp with modest latency; memory and integer-conversion forms add load pressure and extra uOps.
- State save/restore ops (`fldenv`, `fnstenv`, `fxsave`, `fxrstor`) dominate cost and resource usage.
- This file is useful for learning which x87 ops LLVM models precisely versus which ones are effectively “expensive side-effecting legacy ops.”
