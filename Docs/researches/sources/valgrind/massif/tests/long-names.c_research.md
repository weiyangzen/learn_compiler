# Research: sources/valgrind/massif/tests/long-names.c

## Purpose
This fixture verifies Massif output can handle very long function names without truncation.

## Important APIs and Data Structures
- Uses a macro `A2500` to generate an extremely long identifier.
- The generated function recursively calls itself and allocates memory.

## Control Flow
- `main` calls the long-named function with depth 3.
- Each recursive level allocates 2000 bytes and recurses until `n` reaches zero.

## Dependencies
- Depends on C compiler support for very long identifiers.
- Depends on debug information preserving long symbol names in a form Massif can print.

## Integration Points
- Exercises Valgrind debuginfo name retrieval and Massif tree/string output paths.

## Risks
- Toolchain identifier-length limits or debug-info truncation would change expected output.
- Recursive calls may be optimized unless build settings preserve the stack sufficiently.

## Test/Build Signals
- Passing output should include the full long function name in Massif attribution.
