# Research: sources/yasm/tools/genperf/standard.h

## Purpose
Small portability/type header used by the perfect-hash implementation.

## Important APIs/Data Structures
Defines `ub4`, `ub2`, `ub1`, `word`, bit macros, alignment macro, and boolean constants.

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
