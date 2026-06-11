# Research: sources/llvm-project/llvm/utils/TableGen/Common/AsmWriterInst.h

Source group: `group-007275-3adde85a161a`
Grouped report: `Docs/researches/groups/group-007275-3adde85a161a_research.md`

## `sources/llvm-project/llvm/utils/TableGen/Common/AsmWriterInst.h`
- Purpose: Declares the lightweight representation used by asm-writer parsing/emission: `AsmWriterOperand` and `AsmWriterInst`.
- Important symbols: `AsmWriterOperand::OpType`, fields `MIOpNo`, `Str`, `MiModifier`, `PCRel`, comparison operators, `getCode`; `AsmWriterInst` fields `Operands`, `CGI`, `CGIIndex`, constructor, `MatchesAllButOneOp`, and private `AddLiteralString`.
- Dependencies: Only forward-declares `CodeGenInstruction`; implementation lives in the paired `.cpp`. This header is part of `LLVMTableGenCommon`.
- Integration role: Defines the in-memory ABI between asm string parsing and the higher-level asm-writer generators. `AddLiteralString` coalesces adjacent literal fragments to reduce emitted operand count.
- Risks: `MatchesAllButOneOp`’s documented comment says “Otherwise return ~0” while implementation in `.cpp` distinguishes identical (`~0U`) from multiple mismatches (`~1U`), so the header comment is lossy relative to behavior.
- Study notes: `PCRel` is preserved at operand level, allowing `getCode` to optionally pass `Address` when generating printer calls.
