# Research: sources/llvm-project/orc-rt/include/orc-rt/sps-ci/SimpleNativeMemoryMapSPSCI.h

## Purpose
Declares the registration entry point for simple native memory map SPS wrapper symbols in a `SimpleSymbolTable`, forming the public header for one ORC-RT SPS C-interface module.

## Important APIs and Data Structures
The exported API is `orc_rt::sps_ci::addSimpleNativeMemoryMap(SimpleSymbolTable &ST)`, returning `Error`. The only required data structure in the declaration is `SimpleSymbolTable`, which receives symbol-name/address pairs.

## Control Flow
Callers pass a symbol table during bootstrap or service construction. The implementation adds one or more wrapper-function entries and returns success or the first duplicate/conflict error from the symbol table.

## Dependencies
Depends on `orc-rt/SimpleSymbolTable.h`, which supplies both `SimpleSymbolTable` and ORC-RT `Error` transitively. The concrete wrapper symbols are defined in the matching `.cpp` file under `lib/executor/sps-ci`.

## Integration Points
The header is included by bootstrap construction and by tests that verify registration. It is the narrow compile-time contract between clients that need symbols and the implementation that defines wrappers.

## Risks
Risks include registration-name drift between header users and implementation, duplicate symbols when composing interfaces, and failure to update the aggregate registration path when new service wrappers are added.

## Test and Build Signals
Build signals are successful compilation of the matching SPSCI implementation and bootstrap users. Test signals are registration tests and direct wrapper-call tests for the relevant service.
