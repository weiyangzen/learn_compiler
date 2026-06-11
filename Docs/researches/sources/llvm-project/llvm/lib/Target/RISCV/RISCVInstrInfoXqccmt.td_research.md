# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXqccmt.td

Source group: `group-006570-a0bfe4ba4455`
Grouped report: `Docs/researches/groups/group-006570-a0bfe4ba4455_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXqccmt.td`
- Purpose: defines Qualcomm’s `Xqccmt` compressed jump-table extension, a `Zcmt`-like feature with alternate-link-register metadata on `qc.cm.jalt`.
- Important symbols/config: only two instructions are defined, `QC_CM_JT` and `QC_CM_JALT`, both under `Predicates = [HasVendorXqccmt]` and `DecoderNamespace = "Xqccmt"`.
- Dependencies: built on `RVInst16CJ`; `QC_CM_JALT` uses `uimm8ge32` while `QC_CM_JT` uses `uimm5`.
- Integration role: exposes compressed jump-table dispatch instructions; `QC_CM_JALT` conservatively lists both `X1` and `X5` as defs because jump-table entry bit 0 selects the runtime link register.
- Risks/study notes: the visible code documents an ABI-significant semantic that is not obvious from the encoding alone; conservative dual-def modeling is correct but may pessimistically affect liveness/allocation analyses.
