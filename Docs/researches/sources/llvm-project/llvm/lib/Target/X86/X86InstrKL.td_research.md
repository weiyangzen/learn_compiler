# Research: sources/llvm-project/llvm/lib/Target/X86/X86InstrKL.td

Source group: `group-006624-aad0781c88fd`
Grouped report: `Docs/researches/groups/group-006624-aad0781c88fd_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86InstrKL.td`
- Purpose: defines Intel Key Locker and Wide Key Locker instructions.
- Important symbols/configuration:
  - `Encodekey` class builds `ENCODEKEY128`/`ENCODEKEY256`.
  - `Aesencdec` multiclass emits `AESENC128KL`, `AESDEC128KL`, `AESENC256KL`, `AESDEC256KL` memory forms with explicit SelectionDAG patterns returning `VR128` and `EFLAGS`.
  - `Aesencdecwide` emits wide memory-only forms (`AESENCWIDE*KL`, `AESDECWIDE*KL`).
  - Feature gates: `HasKL` and `HasWIDEKL`.
  - Fixed-register conventions are explicit: `LOADIWKEY` uses `[XMM0, EAX]`; `ENCODEKEY*` clobber multiple XMM registers plus `EFLAGS`.
- Dependencies: generic instruction templates (`I`), `opaquemem`, register classes (`VR128`, `GR32`), predicates from `X86InstrPredicates.td`, and intrinsic/pattern names such as `X86aesenc128kl` and `int_x86_loadiwkey`.
- Integration role: exposes both assembler encodings and ISel patterns for Key Locker operations, with scheduler class `WriteSystem`.
- Risks:
  - Heavy implicit `Uses`/`Defs` mean correctness depends on exact register-clobber modeling.
  - Wide forms have empty patterns and no explicit outputs, so visible support here is primarily encoding/MC metadata.
  - `opaquemem` indicates intentionally loose memory typing; downstream passes must rely on instruction semantics, not operand type precision.
- Study notes: distinguish ordinary KL (`HasKL`) from Wide KL (`HasWIDEKL`); the former has more explicit IR patterns, the latter is mostly side-effecting memory/system-style surface.
