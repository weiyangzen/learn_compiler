# Research: sources/llvm-project/mlir/lib/AsmParser/CMakeLists.txt

## Purpose
This CMake file declares the `MLIRAsmParser` library target and enumerates the parser implementation translation units that build MLIR textual assembly parsing support.

## Important APIs/data structures
- `add_mlir_library(MLIRAsmParser ...)` is the only build declaration.
- Source files listed are `AffineParser.cpp`, `AsmParserState.cpp`, `AttributeParser.cpp`, `DialectSymbolParser.cpp`, `Lexer.cpp`, `LocationParser.cpp`, `Parser.cpp`, `Token.cpp`, and `TypeParser.cpp`.
- `ADDITIONAL_HEADER_DIRS` points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Parser`.
- `LINK_LIBS PUBLIC MLIRIR` exposes the dependency on the core IR library.

## Control Flow
There is no runtime control flow. At configure/build time, MLIR's CMake helpers create the library target, compile the listed sources, add public include metadata, and link the result against `MLIRIR`.

## Dependencies
The target depends on MLIR's CMake infrastructure and the `MLIRIR` target. The source list establishes compile-time coupling between lexing, base parsing, affine/type/attribute/location parsing, dialect symbol parsing, parser state, and token utilities.

## Integration Points
Downstream MLIR libraries and tools that need textual parsing link against `MLIRAsmParser`. The public link to `MLIRIR` makes IR definitions available to consumers that use parser APIs.

## Risks
Omitting a parser source here would compile headers but fail at link time for the missing implementation. Adding a translation unit with an unlisted dependency may require updating `LINK_LIBS`. The file list is also a useful build-scope signal: headers such as `Parser.h`, `Lexer.h`, `ParserState.h`, and `AsmParserImpl.h` are compiled indirectly through these sources.

## Test/build signals
A successful build of the `MLIRAsmParser` target validates this file. Parser unit and lit tests exercise the linked library through MLIR tools that parse textual IR.
