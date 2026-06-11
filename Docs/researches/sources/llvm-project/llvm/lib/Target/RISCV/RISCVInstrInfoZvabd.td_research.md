# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvabd.td

Source group: `group-006571-637a70b70959`
Grouped report: `Docs/researches/groups/group-006571-637a70b70959_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvabd.td`
- Purpose: vector absolute-value / absolute-difference extension `Zvabd`.
- Important symbols/configuration: real vector instructions `VABS_V`, `VABD_VV`, `VABDU_VV`, widening accumulate forms `VWABDA_VV/VWABDAU_VV`; pseudo multiclasses for masked/VL-aware lowering; custom VL SDNodes like `riscv_abs_vl`, `riscv_abds_vl`, `rvv_vwabda_vl`.
- Dependencies: sits on RVV TableGen infrastructure (`VALUV*`, `VPseudo*`, vector type lists, `Sched*`, masking/passthru policy helpers).
- Integration role: exposes raw instructions, then defines pseudo instructions and patterns for both LLVM IR ops (`abs`, `abds`, `abdu`) and RVV intrinsics, including masked/VL forms and widening ternary ops.
- Risks: legality is restricted to SEW 8/16 for some ops via filtered vector lists; forgetting those filters would produce reserved encodings.
- Study notes: pseudo generation and vector-type filtering are the important parts, more than the handful of real op definitions.
