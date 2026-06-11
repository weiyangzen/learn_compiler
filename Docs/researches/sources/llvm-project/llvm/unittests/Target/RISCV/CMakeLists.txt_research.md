# Research: sources/llvm-project/llvm/unittests/Target/RISCV/CMakeLists.txt

Source group: `group-007265-df819e1f8606`
Grouped report: `Docs/researches/groups/group-007265-df819e1f8606_research.md`

## `sources/llvm-project/llvm/unittests/Target/RISCV/CMakeLists.txt`
Purpose: declares RISCV target unittests and backend link requirements. Important configuration: backend include directories plus link components spanning analysis, asm parsing, codegen, MC, passes, SelectionDAG, and RISCV codegen/desc/info. Integration role: ties together MC analysis, instr-info, and SelectionDAG tests under `RISCVTests`. Study note: the component list signals these tests exercise both IR-to-DAG logic and lower-level opcode metadata.
