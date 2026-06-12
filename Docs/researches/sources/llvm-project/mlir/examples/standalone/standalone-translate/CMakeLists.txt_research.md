# Research: sources/llvm-project/mlir/examples/standalone/standalone-translate/CMakeLists.txt

## Purpose
Builds the standalone translation driver.

## Important APIs/Data Structures
Target `standalone-translate`, LLVM component `Support`, global `MLIR_DIALECT_LIBS` and `MLIR_TRANSLATION_LIBS`, plus MLIR translation/parser/support libraries.

## Control Flow
The file declares the executable, applies compile flags, links global dialect/translation libraries and required MLIR core libraries, then checks link libraries.

## Dependencies
Depends on global MLIR library properties populated before tools/examples and on MLIR translation support libraries.

## Integration Points
Integrated as an example `mlir-translate`-style tool in the standalone project and included in test dependencies.

## Risks
Using global dialect/translation properties can link more than the standalone example strictly needs.

## Test/Build Signals
Signals are a built `standalone-translate` executable and clean link check.
