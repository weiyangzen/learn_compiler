# Research: sources/sparse/target-alpha.c

## Purpose
`target-alpha.c` defines Sparse's Alpha target descriptor, preprocessor macros, and Alpha-specific builtins.

## Important APIs/Data Structures
The file exports `const struct target target_alpha`. `predefine_alpha()` defines `__alpha__` and `__alpha`. `builtins_alpha` declares several long-returning Alpha builtins such as `__builtin_alpha_cmpbge`, `ext*`, and `ins*`.

## Control Flow
Target initialization is data-driven: when Alpha is selected, target core code uses the descriptor, calls `predefine_alpha()`, and registers `builtins_alpha`.

## Dependencies
It depends on `symbol.h`, `target.h`, `machine.h`, and `builtin.h` for ctype globals, `struct target`, machine ids, and builtin declarations.

## Integration Points
The descriptor is declared externally in `target.h` and selected by target parsing/configuration code outside this file.

## Risks
Builtin signatures are hard-coded to `long_ctype`; ABI mismatches would affect semantic checking. The target sets LP64 and 64-bit long double, so type-size assumptions should match Alpha expectations.

## Test/Build Signals
Signals include successful target table linkage, predefined Alpha macros under Alpha mode, and recognition of the listed builtins.
