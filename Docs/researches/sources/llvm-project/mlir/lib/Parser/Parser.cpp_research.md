# Research: sources/llvm-project/mlir/lib/Parser/Parser.cpp

## Purpose
This file implements the unified MLIR source parsing entry points, dispatching between textual assembly parsing and bytecode reading for files, strings, and source managers.

## Important APIs/data structures
Important APIs include overloads of `parseSourceFile`, `parseSourceString`, the helper `loadSourceFileBuffer`, and `getLineAndColStart`. Key data structures are `llvm::SourceMgr`, `llvm::MemoryBuffer`, `ParserConfig`, `Block`, `LocationAttr`, and `FileLineColLoc`.

## Control Flow
Parsing starts from either an existing `SourceMgr`, shared `SourceMgr`, filename, or string. Filename overloads create or populate a source manager using `MemoryBuffer::getFileOrSTDIN`. String parsing builds an in-memory buffer. The source-manager overload optionally computes a `FileLineColLoc`, detects bytecode via `isBytecode`, and dispatches to `readBytecodeFile` or `parseAsmSourceFile`.

## Dependencies
The file includes `mlir/Parser/Parser.h`, `mlir/AsmParser/AsmParser.h`, `mlir/Bytecode/BytecodeReader.h`, and `llvm/Support/SourceMgr.h`. It depends on bytecode and assembly parser implementations through the `MLIRParser` target.

## Integration Points
Tools and libraries call these functions to populate an MLIR block from input. Crash reproducer parsing also attaches resources through `ParserConfig` before using these parser entry points.

## Risks
`loadSourceFileBuffer` rejects source managers that already have buffers, so multi-buffer parsing is intentionally unsupported here. `getLineAndColStart` only adjusts source locations for nested buffers when the last buffer is contained in the main buffer. Bytecode/text dispatch depends on accurate bytecode detection.

## Test/build signals
Tests should cover parsing from files, stdin-like filenames, strings, regular `SourceMgr`, shared `SourceMgr`, source file location reporting, and bytecode/text dispatch. Build signals come from successful linkage against assembly parser, bytecode reader, and core IR.
