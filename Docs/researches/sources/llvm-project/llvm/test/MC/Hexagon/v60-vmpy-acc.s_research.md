# Research: sources/llvm-project/llvm/test/MC/Hexagon/v60-vmpy-acc.s

Source group: `group-006915-5e8ca2aa694d`
Grouped report: `Docs/researches/groups/group-006915-5e8ca2aa694d_research.md`

## `sources/llvm-project/llvm/test/MC/Hexagon/v60-vmpy-acc.s`
HVX multiply-accumulate coverage with scalar-register and vector-register multiplier sources. Important instructions include `vdmpy`, `vrmpy`, `vtmpy`, `vmpy`, `vmpa`, `vmpyi`, `vmpyo`, and `vdsad`, mostly in `+=` forms; it integrates as accumulation-path encoding coverage. Risk is dense DSP semantics and mixed destination widths; study by accumulator width and source lane type.
