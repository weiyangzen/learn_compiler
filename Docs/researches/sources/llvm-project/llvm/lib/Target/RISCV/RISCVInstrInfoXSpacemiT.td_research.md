# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXSpacemiT.td

Source group: `group-006570-a0bfe4ba4455`
Grouped report: `Docs/researches/groups/group-006570-a0bfe4ba4455_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVInstrInfoXSpacemiT.td`
- Purpose: introduces SpacemiT vector dot-product instructions, including base and sliding-window variants.
- Important symbols/config: gated by `DecoderNamespace = "XSMT"` and `Predicates = [HasVendorXSMTVDot, IsRV64]`; generated records come from `SMTVMADot` and `SMTVMADotSlide` over `VTypeEncodes` and `SlideEncodes`.
- Dependencies: includes `RISCVInstrFormatsSpacemitV.td` and relies on predeclared encode tables plus vector constraints `VS1VS2Constraint = WidenV`, `DestEEW = EEWSEWx4`, `ElementsDependOn = EltDepsNone`.
- Integration role: purely defines concrete instruction records in this excerpt; no pseudo or pattern layer is shown here.
- Risks/study notes: comments impose even-register requirements for `vd` and sometimes `vs1`, but the visible code does not enforce that structurally; this is a notable ABI/assembler validation concern if checking is implemented elsewhere.
