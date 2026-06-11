# Research: sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedGenericOOO.td

Source group: `group-006574-553f6b7ee259`
Grouped report: `Docs/researches/groups/group-006574-553f6b7ee259_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/RISCVSchedGenericOOO.td`
- Purpose: a generic out-of-order fallback model for RISC-V targets without a tuned CPU schedule. It intentionally stays broad and scalar-focused.
- Important symbols/configuration: `GenericOOOModel` assumes a 6-issue, 192-entry ROB machine with `LoadLatency = 4` and `MispredictPenalty = 8`. Resource groups abstract the machine into `GenericOOOALU`, `GenericOOOLSU`, and `GenericOOOFPU`, with dedicated mul/div subresources.
- Scalar scheduling coverage is broad: integer ALU, mul/div/rem, loads/stores, atomics, scalar FP arithmetic/div/sqrt/conversions, CSR, and several bitmanip/Z* extensions. Most latencies are simple constants; non-pipelined units use `ReleaseAtCycles` equal to latency.
- Dependencies: uses common RISCV schedule write/read identifiers and unsupported-extension multiclasses. There is no local helper math; this file depends mostly on shared TableGen records rather than custom metaprogramming.
- Integration role: serves as a portable baseline for scheduler heuristics when a more specific microarchitecture model is unavailable. It is likely chosen for “generic OOO” CPUs or codegen experiments where exact vendor tuning is absent.
- Risks: the header explicitly says “TODO: Add vector scheduling,” and `UnsupportedSchedV` confirms RVV is not modeled. Extension support is uneven: some scalar extensions are modeled (`Zabha`, `Zba`, `Zbb`, `Zbc`, `Zbs`, `Zbkb`, `Zbkx`, `Zfa`, `Zfh`), others are explicitly unsupported (`Q`, `Zvk`, `SFB`, `Xsf`).
- Study notes: this is the simplest file in the set. It is useful as a contrast model for understanding what vendor-specific files add: custom resource topology, vector occupancy formulas, and variant/predicate-based schedule selection.
