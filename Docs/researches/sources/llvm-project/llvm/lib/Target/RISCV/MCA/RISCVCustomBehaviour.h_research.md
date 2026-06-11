# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCA/RISCVCustomBehaviour.h

Source group: `group-006560-2d8baafa936b`
Grouped report: `Docs/researches/groups/group-006560-2d8baafa936b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCA/RISCVCustomBehaviour.h`
- Purpose: declares the llvm-mca RISC-V instrument types and instrument manager.
- Important symbols: `RISCVLMULInstrument`, `RISCVSEWInstrument`, and `RISCVInstrumentManager` with overrides for instrument support/creation, auto-instrument extraction from `MCInst`, and sched-class override.
- Dependencies: MC instruction types and MCA `CustomBehaviour` APIs.
- Integration role: defines the public MCA-side extension points used during target registration in the `.cpp`.
- Risks: the API exposes target-specific instruments as stringly-typed descriptors/data, so callers and tests need exact descriptor/data spelling (`RISCV-LMUL`, `RISCV-SEW`, `M1`, `E32`, etc.).
- Study notes: this header is small; the real semantics live in the `.cpp`, but the override points here describe the full MCA customization surface.
