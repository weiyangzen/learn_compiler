# Research: sources/sparse/target-nios2.c

## Purpose
`target-nios2.c` defines the Nios II target descriptor, target macros, fast integer ctype overrides, and selected builtins.

## Important APIs/Data Structures
It exports `target_nios2`. `init_nios2()` sets fast16 and fast32 ctypes. `predefine_nios2()` emits uppercase/lowercase Nios II macros and endian macros. `builtins_nios2` declares `__builtin_rdctl`, `__builtin_wrctl`, and `__builtin_custom_ini`.

## Control Flow
Target setup uses the init callback, predefine callback, and builtin table from the descriptor.

## Dependencies
It depends on `symbol.h`, `target.h`, `machine.h`, and `builtin.h`.

## Integration Points
The descriptor configures LP32 and 64-bit long double. The builtins integrate with Sparse's builtin function registration.

## Risks
Builtin coverage is partial and signatures are fixed. Endian macros depend on target configuration setting `arch_big_endian` before preprocessing.

## Test/Build Signals
Signals include macro emission for both endian modes, recognition of the builtin names, and fast integer ctype overrides.
