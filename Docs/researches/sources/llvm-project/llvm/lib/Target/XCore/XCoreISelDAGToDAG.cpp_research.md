# Research: sources/llvm-project/llvm/lib/Target/XCore/XCoreISelDAGToDAG.cpp

Source group: `group-006636-19a902a14fa4`
Grouped report: `Docs/researches/groups/group-006636-19a902a14fa4_research.md`

## `sources/llvm-project/llvm/lib/Target/XCore/XCoreISelDAGToDAG.cpp`
Implements XCore DAG-to-DAG instruction selection on top of generated patterns, with a few custom selectors.

Notable custom pieces:
- `SelectADDRspii` matches frame-index plus nonnegative word offsets.
- `SelectInlineAsmMemoryOperand` lowers memory constraints for `CPRelativeWrapper` and `DPRelativeWrapper`.
- `Select` folds some constants into `MKMSK_rus`, large constants into constant-pool loads, and delegates most cases to generated code.
- `tryBRIND` recognizes `brind(int_xcore_checkevent(...))` and rewrites it into `SETSR`/`CLRSR` plus either `BRFU_lu6` or `BAU_1r`, preserving chain/glue correctly.

Dependencies include `SelectionDAGISel`, generated `XCoreGenDAGISel.inc`, XCore intrinsics, and machine memory operands. Integration role: final instruction selection after legal DAG formation.

Risks/study notes: the `checkevent` branch rewrite is very target-specific and chain-sensitive; `replaceInChain` assumes at most one token-factor layer. Constant handling is split between selection and lowering, so some materialization policy lives here rather than only in `XCoreISelLowering`.
