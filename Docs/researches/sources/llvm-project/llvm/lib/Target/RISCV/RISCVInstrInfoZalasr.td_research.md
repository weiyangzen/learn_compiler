# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZalasr.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZalasr.td`
- Purpose: models `Zalasr` load-acquire / store-release atomics.
- Important symbols/configuration: `LAQ_r` and `SRL_r` templates over AMO opcode space; multiclasses produce only `.aq/.aqrl` loads and `.rl/.aqrl` stores; patterns `PatLAQ`/`PatSRL`.
- Dependencies: built on `RVInstRAtomic`; uses atomic DAG operators like `acquiring_load`, `seq_cst_load`, `releasing_store`, `seq_cst_store`.
- Integration role: converts LLVM atomic load/store IR forms into explicit acquire/release instructions, with comments noting psABI/A.7 preference for `seq_cst` lowering to `.aq` or `.rl` instead of `.aqrl`.
- Risks: semantics are compact but easy to misread because seq_cst does not always pick the strongest-looking encoding. RV32/RV64 split for `LW` vs `LD/SD` matters.
- Study notes: this file is almost entirely about lowering policy; instruction encoding itself is straightforward.
