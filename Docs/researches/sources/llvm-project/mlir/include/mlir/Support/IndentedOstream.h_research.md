# Research: sources/llvm-project/mlir/include/mlir/Support/IndentedOstream.h

## Purpose
This header defines a `raw_ostream` wrapper that automatically indents textual output, especially generated C++ or structured diagnostics.

## Important APIs/Data Structures
`raw_indented_ostream` wraps an underlying `raw_ostream`, tracks current indentation, line starts, reindent state, and an optional prefix. `DelimitedScope` is an RAII helper that prints opening and closing text and optionally indents within the scope. Public methods include `scope`, `printReindented`, `indent`, `unindent`, and `getOStream`.

## Control Flow
Writes flow through `write_impl`, which splits on newlines and inserts indentation at line starts. `printReindented` computes the least leading whitespace of non-empty lines, strips that much from each line, applies the current indent and optional prefix, and restores state afterward.

## Dependencies
It depends on `mlir/Support/LLVM.h` and LLVM `raw_ostream`.

## Integration Points
TableGen code emission helpers use this stream to write declarations, definitions, method bodies, and extra snippets with stable indentation.

## Risks
The stream is unbuffered and stateful. Incorrect scope lifetime can emit closing text at unexpected points. `printReindented` manipulates shared fields, so nested reindent use must remain disciplined.

## Test/Build Signals
Tests should verify indentation across multi-line writes, empty lines, Windows line endings, scope open/close behavior, extra prefixes, and unindent clamping at zero.
