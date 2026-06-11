# Research: sources/llvm-project/llvm/test/TableGen/AsmWriterPCRelOp.td

Source group: `group-006989-4ad8a5d7d638`
Grouped report: `Docs/researches/groups/group-006989-4ad8a5d7d638_research.md`

## `sources/llvm-project/llvm/test/TableGen/AsmWriterPCRelOp.td`
Purpose: checks asm-writer selection of `printOperand` vs PC-relative-specific printing based on operand type. Key defs are `IntOperand`, `PCRelOperand` (`OperandType = "OPERAND_PCREL"`), and instructions `foo`/`bar`. Integration role: validates that only PC-relative operands use `printOperand(MI, Address, ...)`. Risk/study note: this guards printing ABI, not instruction semantics.
