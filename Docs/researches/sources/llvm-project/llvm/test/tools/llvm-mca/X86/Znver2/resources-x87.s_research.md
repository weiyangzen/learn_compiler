# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-x87.s

Source group: `group-007162-2e1d9979984e`
Grouped report: `Docs/researches/groups/group-007162-2e1d9979984e_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/Znver2/resources-x87.s`
Purpose: regression test for Znver2 `llvm-mca` modeling of legacy x87 stack/FPU instructions, including arithmetic, compares, loads/stores, environment save/restore, transcendental ops, and x87/XMM state-management instructions.

Important configuration and symbols:
- Same driver pattern as above, using `-mcpu=znver2 -instruction-tables`.
- Uses x87 mnemonics across stack ops (`fld`, `fstp`, `fxch`), arithmetic (`fadd`, `fmul`, `fdiv`, `fsub` and integer variants), compares (`fcom`, `fucom`, `fcomi`), and state ops (`fldcw`, `fnstenv`, `fxsave`, `fxrstor`).
- Resource table shows x87 work landing mostly on FPU resources `Zn2FPU0..3`, with AGU use only for memory forms.

Dependencies and integration role:
- Depends on assembler canonicalization plus Znver2 x87 scheduling data exposed through `llvm-mca`.
- Serves as a focused regression surface for a legacy but still supported execution domain that is easy to break when scheduler data changes.

Visible model behavior worth noting:
- Many x87 arithmetic ops are single-uop with FPU resource pressure and modest latency/throughput.
- Division and square root are much slower (`fdiv*` throughput `5.00`, `fsqrt` latency/throughput `20`).
- Memory forms add AGU pressure on top of FPU execution.
- Many environment/control/transcendental ops are marked `U` with latency `100`, again suggesting conservative/special handling.
- The checked output normalizes some source mnemonics: visible input `fsave (%eax)` is represented as `wait` plus `fnsave (%eax)`, so the test also covers assembler/disassembler canonicalization effects.

Risks and study notes:
- Alias/canonicalization effects are a real maintenance hazard here; changing printer behavior can fail the test even if the model is unchanged.
- x87 stack semantics are not described directly; this file validates performance tables, not correctness of stack-state transitions.
- Useful for seeing which x87 operations LLVM treats as genuinely scheduled FPU work versus opaque side-effect-heavy instructions.
