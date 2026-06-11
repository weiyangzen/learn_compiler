# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvvm.td

Source group: `group-006572-56536dd05a32`
Grouped report: `Docs/researches/groups/group-006572-56536dd05a32_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoZvvm.td`
- Purpose: defines experimental integrated matrix extension instructions in the `Zvvm` family.
- Important symbols: custom `VScaleAsmOperand`/`VScaleOp` for mandatory `v0.scale`; instruction classes `VIMEMACVV`, `VFMEMACVV`, `VFMEMACScaleVV`, `VIFMEMACScaleVV`; real ops for integer matrix MAC (`VMMACC_VV` etc.) and floating/scaled variants (`VFWMMACC_VV_SCALE`, `VFWIMMACC_VV`, etc.).
- Dependencies/config: gated by `HasStdExtZvvmm` and `HasStdExtZvvfmm`; FP forms mark `Uses = [FRM, VL, VTYPE]` and `mayRaiseFPException = true`; scale forms require `vm = 0` and explicit `VScaleOp`.
- Integration role: MC/asm encoding layer for the matrix ISA subset, including special microscaling syntax and temporary MC bring-up enablement for integer-input MX forms.
- Risks/study notes: there are no pseudos or patterns here, only instruction definitions; the comment explicitly says integer-input microscaling forms are temporarily over-gated under experimental `zvvfmm`, so feature modeling is incomplete by design.
