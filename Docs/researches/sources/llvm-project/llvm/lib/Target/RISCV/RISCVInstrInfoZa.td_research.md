# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZa.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZa.td`
- Purpose: implements standard atomic subextensions `Zacas`, `Zawrs`, and `Zabha`.
- Important symbols/configuration: custom GPR-pair asm operands for RV32/RV64 CAS widths; `AMO_cas`/`AMO_cas_aq_rl` templates; `AMOCASPat` multiclass modeling memory-order variants and `Ztso` interaction; `WRSInst` for `wrs.nto/sto`; byte/halfword AMOs and optional `AMOCAS_B/H`.
- Dependencies: depends on base atomic instruction templates (`RVInstRAtomic`, `AMO_rr_aq_rl`, `AMOPat`) and predicate plumbing (`HasStdExtZacas/Zawrs/Zabha`, `NoStdExtZtso`, `IsRV32/64`).
- Integration role: bridges LLVM atomic nodes (`atomic_cmp_swap_*`, `atomic_load_*`, `atomic_swap_*`) to exact AMO encodings, including different aq/rl lowering based on TSO availability.
- Risks: ordering semantics are encoded in duplicated pattern families; mistakes here change memory model behavior rather than syntax only. RV32/RV64 register-pair handling is another sensitive area.
- Study notes: the key logic is in `AMOCASPat`, not just the instruction defs. That multiclass is where memory-order lowering policy lives.
