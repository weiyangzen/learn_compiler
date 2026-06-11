# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-lzcnt.s

Source group: `group-007100-b16890c66fee`
Grouped report: `Docs/researches/groups/group-007100-b16890c66fee_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-lzcnt.s`
- Purpose: validates BtVer2 scheduling for `lzcnt` in 16-, 32-, and 64-bit register and memory-source forms.
- Key configuration: small, focused file using the standard `llvm-mca` instruction-table harness and per-resource checks.
- Visible behavior: all register forms are modeled identically at 1 uOp, 1-cycle latency, 0.50 throughput; all memory forms are 1 uOp, 4-cycle latency, 1.00 throughput with `MayLoad`.
- Dependencies and integration: relies on the BtVer2 ALU/load model only; resource pressure is limited to `JALU0`, `JALU1`, and `JLAGU` for memory operands.
- Risks: this is easy to conflate with nearby bit-counting families (`tzcnt`, `bsr`-style behavior), so its main value is keeping `lzcnt`’s simple cost model pinned explicitly.
- Study notes: it pairs well with `resources-bmi1.s`: `lzcnt` is modeled as a cheaper single-uop count operation, whereas `tzcnt` in the BMI1 file is modeled as a 2-uop op on BtVer2.
