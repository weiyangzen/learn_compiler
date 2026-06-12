# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/Templates/Header.txt

## Purpose
Common banner emitted at the beginning of every generated IRDL-to-C++ output stream.

## Important APIs/data structures
Contains no APIs; it is a raw text template consumed by `headerTemplateText`.

## Control Flow
Written once before declaration and definition macro sections are emitted.

## Dependencies
Depends only on the local templating include mechanism that turns this text file into a C++ raw string literal.

## Integration Points
Provides generated-file provenance and separates the generated file from handwritten sources.

## Risks
It carries no include guards or includes by itself; consumers still need to arrange generated-file inclusion patterns correctly.

## Test/build signals
Text-based translation tests can assert the banner is emitted once and before the macro-gated sections.
