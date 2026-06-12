# Research: sources/sparse/target-x86.c

## Purpose
Defines i386, x86_64, and x32 target descriptors, including predefined macros, x86 builtin exposure, long double layout, integer fast type choices, and OS-specific ABI corrections.

## Important APIs/Data Structures
Exports `target_i386` and `target_x86_64`; keeps internal `target_x86_x32`. Hook functions are `predefine_i386()`, `predefine_x86_64()`, `init_x86_common()`, `init_i386()`, `init_x86_x32()`, and `init_x86_64()`. It also declares `builtins_x86_common` for `__builtin_ia32_pause`.

## Control Flow
`target.c` selects an x86 target, then `target_init()` follows `.target_32bit`, `.target_x32bit`, or `.target_64bit` as requested by `-m32`, x32, or `-m64`. The init hooks first apply common OS rules and then per-ABI overrides for fast integer, wchar/wint, int64, intmax, and long double alignment.

## Dependencies
`symbol.h`, `target.h`, `machine.h`, and `builtin.h` provide type symbols, target contract, OS constants, and builtin descriptors.

## Integration Points
Integrated with command-line architecture and bitness handling; consumers rely on the exported descriptors and builtins when parsing/expanding x86 source and preprocessor probes.

## Risks
Many details are OS-sensitive. A change to one case can silently alter typedef-compatible builtin types or predefined macro behavior for Darwin, BSDs, Cygwin, x32, and i386.

## Test/Build Signals
Architecture validation, builtin tests, and build/link checks for `target_i386` and `target_x86_64` are the main signals; x86 macro probes and long-double layout tests are especially relevant.
