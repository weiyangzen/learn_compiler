# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoA.td

Source group: `group-006567-4a930e0c6982`
Grouped report: `Docs/researches/groups/group-006567-4a930e0c6982_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoA.td`

Defines atomic extension support for RISC-V A/Zalrsc/Zaamo: real LR/SC/AMO instructions, atomic load/store lowering patterns, AMO selection by memory ordering, and fallback pseudos for operations not directly covered by hardware subsets.

Important symbols/configuration:
- `ordering` is a dedicated operand type for pseudo atomic sequences.
- Instruction templates:
  - `LR_r`, `SC_r`, `AMO_rr` plus `*_aq_rl` multiclasses generate plain, `.aq`, `.rl`, and `.aqrl` variants.
  - Predicates cleanly separate `HasStdExtZalrsc`, `HasStdExtZaamo`, `HasStdExtA`, `HasStdExtZtso`, and `IsRV64`.
- Atomic load/store PatFrags (`relaxed_load`, `acquiring_load`, `seq_cst_load`, etc.) encode ordering properties for pattern matching.
- `AMOPat` selects hardware AMOs, choosing AQ/RL bits unless `Ztso` allows plain forms.

Dependencies/integration:
- Reuses base templates and helpers from `RISCVInstrInfo.td`: `LdPat`, `StPat`, `PatGprGpr`, `Load_ri`, `Store_rri`, register classes, and predicates like `HasAtomicLdSt`.
- Comments explicitly defer fence insertion semantics to `RISCVTargetLowering::{emitLeadingFence, emitTrailingFence}`; this file assumes AtomicExpand has already normalized atomic load/store forms.
- Pseudos like `PseudoAtomicLoadAdd32`, `PseudoCmpXchg32`, and masked variants are selection endpoints for later custom expansion in C++.

Risks:
- Ordering constants passed as immediates to pseudos must stay synchronized with LLVM `AtomicOrdering`; this is called out explicitly and is easy to break silently.
- Feature-split logic is subtle: some operations require `Zaamo`, some only `Zalrsc`, and `Ztso` changes which encoding variant is selected.
- Fallback pseudo sequences have explicit `Size` estimates and early-clobber constraints; expansion bugs could corrupt scratch register use or mis-estimate branch/layout cost.

Study notes:
- Separate the file mentally into three cases: native LR/SC, native AMOs, and synthesized pseudo-atomics.
- The masked atomic intrinsics map only to pseudo forms here; that is a useful signpost for where custom inserter logic must exist elsewhere.
- The file documents that “atomic load/store” lowering to ordinary loads/stores is only enabled when atomic support is present, to avoid libcalls/inline-atomics mismatches.
