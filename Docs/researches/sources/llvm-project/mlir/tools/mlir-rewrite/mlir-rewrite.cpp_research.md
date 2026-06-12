# Research: sources/llvm-project/mlir/tools/mlir-rewrite/mlir-rewrite.cpp

## Purpose
This file implements `mlir-rewrite`, a small source-level MLIR rewriting tool. It parses MLIR while retaining parser source ranges, registers named rewriter functions, and emits rewritten source text through an LLVM `RewriteBuffer`.

## Important APIs/data structures
- `RewritePad` owns `MLIRContext`, `SourceMgr`, `DialectRegistry`, `FallbackAsmResourceMap`, `AsmParserState`, parsed IR block, and `RewriteBuffer`.
- `OperationDefinition` records source locations for parsed operations, result groups, and operation names.
- `getOpRange`, `getOpNameRange`, and `isGeneric` interpret parser-state source locations.
- `RewriterInfo`, `RewriterFunction`, `RewriterRegistration`, and `RewriterNameParser` implement a global registry exposed as command-line choices.
- Built-in rewriters are `simple-rename` and `mark-ranges`.

## Control flow
`main` parses input/output and rewriter selection options, rejects missing rewriter selection, initializes `RewritePad`, opens output, invokes the selected rewriter, and writes the accumulated rewrite buffer on success. `RewritePad::init` registers all dialects, opens the input file, initializes source-manager and rewrite buffer state, allows unregistered dialects, and parses the file with `AsmParserState`. `simpleRename` walks parsed IR, matches an operation name, applies a regex substitution to the original source range, and replaces that range. `markRanges` inserts markers around operation ranges, operation names, and pure comment lines.

## Dependencies
It depends on MLIR asm parser/state, IR context/dialects, pass headers, file utilities, parse utilities, LLVM command-line, source-manager, regex, line iteration, managed statics, and rewrite buffers.

## Integration points
The tool connects parser-retained source locations to textual rewrites. It is designed to be extensible through global rewriter registration and plugin-capable build support.

## Risks
Source offsets are computed from pointers into the main memory buffer, so rewriting assumes all ranges belong to that buffer. The operation range heuristic expands to include result groups but may need updates if parser-state location modeling changes. `simple-rename` uses regex replacement over whole operation source ranges, which can rename more text than intended if the regex is broad.

## Test/build signals
Signals include successful parsing with unregistered dialects allowed, failure when no rewriter is selected, and correct output from `simple-rename` or `mark-ranges`. Build signals include successful plugin-capable linking.
