# Research: sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySetP2AlignOperands.cpp

Source group: `group-006608-b4ab72ad5a49`
Grouped report: `Docs/researches/groups/group-006608-b4ab72ad5a49_research.md`

## `sources/llvm-project/llvm/lib/Target/WebAssembly/WebAssemblySetP2AlignOperands.cpp`
Purpose: late `MachineFunctionPass` that rewrites WebAssembly load/store `p2align` immediate operands from the ISel placeholder `0` to the actual log2 alignment from the instruction’s single `MachineMemOperand`.

Important symbols/configuration:
- `WebAssemblySetP2AlignOperands : MachineFunctionPass`
- `rewriteP2Align(MachineInstr&, unsigned OperandNo)`
- Pass registration via `INITIALIZE_PASS` and factory `createWebAssemblySetP2AlignOperands()`
- `DEBUG_TYPE = "wasm-set-p2align-operands"`

Dependencies:
- Uses `WebAssembly::getNamedOperandIdx`, `WebAssembly::GetDefaultP2Align`, `WebAssembly::OPERAND_P2ALIGN`
- Relies on `MachineMemOperand::getAlign/getSize`, `Log2`, and LLVM pass infrastructure

Integration role:
- Runs after instruction selection to materialize alignment immediates before later MIR/WebAssembly lowering passes consume them.
- Preserves CFG and explicitly preserves `MachineBlockFrequencyInfo` and dominators metadata.

Risks:
- Heavy use of `assert` means malformed producer passes or nonconforming instructions fail only in asserts-enabled builds.
- Assumes exactly one mem operand and natural default alignment sizing; unusual pseudo-instructions would violate invariants.
- Clamps “supernatural” alignment down to the opcode default, so extra alignment information is intentionally discarded.

Study notes:
- This is a narrow correctness/encoding fixup pass, not an optimizer.
- The placeholder `0` convention is part of the contract with ISel.
