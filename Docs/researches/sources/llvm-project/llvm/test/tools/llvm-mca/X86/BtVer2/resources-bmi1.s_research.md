# Research: sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-bmi1.s

Source group: `group-007100-b16890c66fee`
Grouped report: `Docs/researches/groups/group-007100-b16890c66fee_research.md`

## `sources/llvm-project/llvm/test/tools/llvm-mca/X86/BtVer2/resources-bmi1.s`
- Purpose: validates BtVer2 scheduling for BMI1 instructions in register and memory forms: `andn`, `bextr`, `blsi`, `blsmsk`, `blsr`, and `tzcnt`.
- Key configuration: same `llvm-mca`/`FileCheck` harness as other files; checks use canonicalized suffixed mnemonics such as `andnl`, `bextrl`, `tzcntq`.
- Visible behavior: `andn` and `bextr` are modeled as cheap 1-uop register ops with memory forms paying load cost; `blsi`/`blsmsk`/`blsr`/`tzcnt` are consistently heavier at 2 uOps, 2-cycle latency, and 1.00 throughput, with memory forms at 5-cycle latency.
- Dependencies and integration: exercises the BtVer2 instruction scheduler and resource model only; resource pressure is confined to `JALU0`, `JALU1`, and `JLAGU` for memory operands.
- Risks: alias/canonical-name drift is the main maintenance hazard. The file assumes all variants of a family should remain uniform, so any backend change that accidentally special-cases one width or mnemonic should be caught here.
- Study notes: useful as a compact reference for BMI1 cost classes on BtVer2: bit-manipulation select/extract ops are “cheap ALU,” while count/isolate family ops are “2-uop ALU + optional load.”
