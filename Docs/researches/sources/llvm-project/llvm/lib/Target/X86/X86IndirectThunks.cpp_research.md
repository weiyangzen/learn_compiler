# Research: sources/llvm-project/llvm/lib/Target/X86/X86IndirectThunks.cpp

Source group: `group-006619-12e0e80e9335`
Grouped report: `Docs/researches/groups/group-006619-12e0e80e9335_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/X86IndirectThunks.cpp`
- Purpose: synthesizes thunk functions used to lower indirect calls/jumps into speculation-safe forms: retpolines and LVI control-flow thunks.
- Important symbols/config:
  - Hard-coded thunk name prefixes: `__llvm_retpoline_*` and `__llvm_lvi_thunk_*`.
  - `RetpolineThunkInserter` chooses thunk emission when retpoline indirect calls/branches are enabled and external thunks are not requested.
  - `LVIThunkInserter` emits a single `r11` thunk when LVI control-flow integrity is enabled.
  - `RetpolineThunkInserter::populateThunk` builds the classic speculation trap loop (`pause; lfence; jmp self`) plus a call target block that overwrites the return address with the indirect target register and `ret`s.
  - `LVIThunkInserter::populateThunk` emits `lfence; jmpq *%r11`.
- Dependencies: relies on generic `IndirectThunks`/`ThunkInserterPass` infrastructure, `MachineModuleInfo`, `X86InstrBuilder`, subtarget feature knobs, and explicit machine instruction building.
- Integration role: generated thunks are consumed by earlier/lower layers that rewrite indirect control flow to use them; this is a codegen-time security mitigation pass rather than IR instrumentation.
- Risks:
  - Register choice is ABI/arch-specific: x86-64 only emits `r11`, x86-32 emits several register-specialized thunks including `edi`.
  - Correctness depends on exact CFG/MIR construction details (`addSuccessor`, block-address-taken flags, pre-instr symbol placement); verifier expectations are worked around explicitly.
  - Security properties are microarchitecture-sensitive; comments note Intel/AMD behavior differences motivating `PAUSE` plus `LFENCE`.
- Study notes: compare the two thunk families by emitted control flow. Retpoline is more elaborate because it traps speculation; LVI thunk is a serialization barrier followed by an indirect jump.
