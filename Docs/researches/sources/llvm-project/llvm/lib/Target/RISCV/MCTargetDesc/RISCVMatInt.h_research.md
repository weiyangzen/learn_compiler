# Research: sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMatInt.h

Source group: `group-006561-6774a3f0944b`
Grouped report: `Docs/researches/groups/group-006561-6774a3f0944b_research.md`

## `sources/llvm-project/llvm/lib/Target/RISCV/MCTargetDesc/RISCVMatInt.h`
Declares the abstract immediate-materialization API. `Inst` stores opcode plus a 32-bit immediate, `OpndKind` categorizes operand shapes, and helpers expose sequence generation, MC lowering, two-register synthesis, and cost estimation. Integration is cross-layer: instruction selection and asm/MC emission can both reuse the same abstract plan. Risk is modest but the API assumes all needed per-step immediates fit in signed 32 bits, which is true for current synthesized opcodes and explicitly asserted.
