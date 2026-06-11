# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXqccmp.td

Source group: `group-006570-a0bfe4ba4455`
Grouped report: `Docs/researches/groups/group-006570-a0bfe4ba4455_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXqccmp.td`
- Purpose: implements Qualcomm’s `Xqccmp` compressed prologue/epilogue extension, similar to `Zcmp` but with reversed push order and an added `qc.cm.pushfp`.
- Important symbols/config: custom register-list operand `reglist_s0` with dedicated parser/decoder/encoder; `RVInstXqccmpCPPPFP` encodes `qc.cm.pushfp`; instructions include `QC_CM_MVA01S`, `QC_CM_MVSA01`, `QC_CM_PUSH`, `QC_CM_PUSHFP`, `QC_CM_POPRET`, `QC_CM_POPRETZ`, `QC_CM_POP`.
- Dependencies: gated by `Predicates = [HasVendorXqccmp]`; reuses compressed instruction classes like `RVInst16CA` and `RVInstZcCPPP`, plus `negstackadj/stackadj`.
- Integration role: models compressed stack frame setup/teardown and special a0/a1 <-> saved-register moves, with explicit `Uses`/`Defs` on `sp`, `fp`, `a0`, and `a1`.
- Risks/study notes: `reglist_s0` intentionally rejects low encodings for `pushfp`; schedules enumerate many store/load reads manually, so they are brittle to register-list semantic changes; no lowering patterns are shown here, so usage may be introduced elsewhere in frame lowering.
