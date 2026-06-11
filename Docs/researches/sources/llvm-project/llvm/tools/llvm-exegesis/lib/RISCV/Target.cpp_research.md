# Research: sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/Target.cpp

Source group: `group-007202-92c7caf17c50`
Grouped report: `Docs/researches/groups/group-007202-92c7caf17c50_research.md`

## `sources/llvm-project/llvm/tools/llvm-exegesis/lib/RISCV/Target.cpp`
- Purpose: large RISC-V `ExegesisTarget` implementation, including RVV-specific snippet generation/config expansion and target-specific passes.
- Important symbols:
  - Hidden CLI knobs: `riscv-vlmax-for-vl`, `riscv-enumerate-rounding-modes`, `riscv-filter-config`.
  - `RISCVSnippetGenerator<BaseT>` decorates serial/parallel generators with RVV `vtype`/`AVL`/rounding-mode enumeration via `annotateWithVType()`.
  - Many RVV helpers: `isMaskedSibling`, `isIneligibleOfSerialSnippets`, `isVectorReduction`, `multiplyLMul`, `isRVVFloatingPointOp`, etc.
  - `ExegesisRISCVTarget` overrides opcode filtering, register initialization, loop-counter emission, memory operand filling, unavailable registers, operand randomization, custom snippet generators, instruction variant generation, and target-specific pass insertion.
  - `addTargetSpecificPasses()` wires preprocessing, VSETVLI insertion, CSR/VXRM setup, postprocessing, and pseudo expansion.
- Dependencies: `ParallelSnippetGenerator`, `SerialSnippetGenerator`, RISCV MC/codegen support, generated `RISCVGenExegesis.inc`, machine-pass builders.
- Integration role: this is one of the most specialized targets; it adapts generic exegesis logic to RVV pseudos, CSR state, and RISC-V register/memory conventions.
- Risks:
  - RVV config explosion is controlled heuristically and truncated by `MaxConfigsPerOpcode`.
  - Some immediate/randomization choices are placeholders (`0`, `X5`, etc.), favoring legal encodings over semantic richness.
  - `getIgnoredOpcodeReasonOrNull()` uses a remembered-MC-opcode trick for RVV pseudo families; comment admits it is imperfect.
  - Memory filling currently ignores `Offset` in most cases.
- Study notes: for RISC-V, the real complexity is not measurement but making legal, meaningful RVV machine code from pseudos.
