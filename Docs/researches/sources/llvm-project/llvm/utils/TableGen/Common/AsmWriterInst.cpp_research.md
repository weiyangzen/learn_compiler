# Research: sources/llvm-project/llvm/utils/TableGen/Common/AsmWriterInst.cpp

Source group: `group-007275-3adde85a161a`
Grouped report: `Docs/researches/groups/group-007275-3adde85a161a_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/AsmWriterInst.cpp`
- Purpose: Parses an instruction’s asm-format string into a sequence of printable operand actions used by asm-writer generators.
- Important symbols: `AsmWriterOperand::getCode`, `AsmWriterInst::AsmWriterInst`, `AsmWriterInst::MatchesAllButOneOp`, helper `isIdentChar`.
- Parsing behavior: The constructor tokenizes literal text, escapes, `$name`, `${name}`, `${name:modifier}`, `${:feature}`, and `$$`. Literal text is normalized for newline, tab, quotes, and backslashes. Parsed machine operands record printer method, MI operand number, modifier, and PC-relative flag.
- Dependencies: Uses `CodeGenInstruction` and its operand metadata (`FlattenAsmStringVariants`, `Operands.getOperandNamed`, `PrinterMethodName`, `OperandType`, `MIOperandNo`), plus TableGen error reporting for malformed asm strings.
- Integration role: This is shared backend support used by asm-writer emission code to turn declarative asm strings into executable C++ output statements.
- Risks: Unsupported escapes or malformed brace/modifier syntax hard-fail generation. Operand lookup assumes every referenced variable name exists in the instruction’s operand list. Comments note that parser feature changes must be mirrored in `AsmPrinter::printInlineAsm`, so divergence is a maintenance hazard.
- Study notes: `getCode` emits raw C++ snippets, not structured IR. The final synthetic operand `"return;"` marks end-of-printer sequence. `MatchesAllButOneOp` supports emitter deduplication/compression by identifying nearly identical print patterns.
