# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-x87.s

Source group: `group-007098-c0768afe06f9`
Grouped report: `Docs/researches/groups/group-007098-c0768afe06f9_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Broadwell/resources-x87.s`
Purpose: Broadwell instruction-table test for x87 stack-FPU instructions, state save/restore ops, and x87 environment/control transfers.

Important configuration/symbols:
- `RUN: llvm-mca -mtriple=x86_64-unknown-unknown -mcpu=broadwell -instruction-tables`
- Covers arithmetic (`fadd/fsub/fmul/fdiv`), comparisons, stack movement (`fld/fst/fxch`), transcendental ops (`fsin`, `fcos`, `fptan`, `fyl2x`), control/state ops (`fninit`, `fldenv`, `fnstenv`, `fxsave`, `fxrstor`).

Dependencies/integration:
- Depends on x87 asm parsing and Broadwell MCA x87 modeling.
- Important because x87 support is niche but still part of LLVM’s correctness surface and ABI/tooling ecosystem.

Risks:
- Many transcendental/stateful instructions use coarse high-latency fallback-style numbers (`100`, large uOp counts).
- Duplicated `frstor`/`fnsave` coverage appears twice; intentional, but easy to overlook in maintenance.
- x87 stack semantics are implicit; the file only validates MCA metadata, not architectural correctness.

Study notes:
- Simple x87 register-register arithmetic is usually 1 uOp and routed through `BWPort1`.
- Memory integer conversions (`fi*`, `fist*`) cost extra uOps versus floating-memory forms.
- `fsqrt` uniquely consumes `BWFPDivider`.
- Environment/state instructions (`fldenv`, `fnstenv`, `fxrstor`) are extremely heavy and dominate port totals.
