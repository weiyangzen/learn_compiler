# Research: sources/llvm-project/llvm/unittests/CodeGen/SelectionDAGNodeConstructionTest.cpp

Source group: `group-007235-8d000ba7e683`
Grouped report: `Docs/researches/groups/group-007235-8d000ba7e683_research.md`

## `sources/llvm-project/llvm/unittests/CodeGen/SelectionDAGNodeConstructionTest.cpp`
- Purpose: verifies canonical poison/undef folding and some constant folding in `SelectionDAG::getNode`.
- Important symbols/config: each test builds a small DAG and checks result collapsing for opcodes like `ADD`, `AND`, `MUL`, `OR`, saturating ops, div/rem, min/max, `XOR`, and `CTLS`.
- Dependencies: `SelectionDAGTestBase`; uses `getPOISON`, `getUNDEF`, `getConstant`, `getAllOnesConstant`, `getCopyFromReg`, and `ConstantSDNode` introspection.
- Integration role: guards DAG-builder semantics before legalization/combines, especially poison dominance and opcode-specific undef identities.
- Risks: these are semantic-policy tests; if LLVM intentionally changes poison/undef treatment, many cases will flip together.
- Study notes: `SDIV`/`UDIV`/`REM` cases are the clearest examples where undef is not symmetric and may become poison on the divisor side.
