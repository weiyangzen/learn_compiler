# Research: sources/yasm/tools/genperf/perfect.h

## Purpose
Shared interface and type definitions for the genperf perfect-hash engine.

## Important APIs/Data Structures
Defines `gencode`, `hashform`, `key`, `bstuff`, `hstuff`, `qstuff`, hash constants, retry constants, and function prototypes.

## Control Flow
This header has no runtime control flow; it defines compile-time types, constants, macros, and function contracts consumed by companion C files.

## Dependencies
Depends on included standard or local headers and on consumers preserving the defined type layout and macro semantics.

## Integration Points
Integrated by inclusion from companion implementation files in the same tool area.

## Risks
Changing constants, typedefs, or structure layout can silently alter generated code or ABI expectations in consumers.

## Test/Build Signals
Compilation of all consumers and stable generated outputs validate the header.
