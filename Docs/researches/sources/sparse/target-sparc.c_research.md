# Research: sources/sparse/target-sparc.c

## Purpose
Defines Sparse target descriptors for SPARC32 and SPARC64, including endian/bitness traits, SPARC predefined macros, SPARC version defaults, and SunOS-specific type/layout adjustments.

## Important APIs/Data Structures
Exports `target_sparc32` and `target_sparc64`; internal hooks include `predefine_sparc()`, `init_sparc32()`, `predefine_sparc32()`, `init_sparc64()`, and `predefine_sparc64()`. It mutates global type descriptors such as `fast16_ctype`, `wchar_ctype`, `wint_ctype`, `bits_in_longdouble`, `max_fp_alignment`, and `funsigned_char`.

## Control Flow
Target selection reaches this file through `target_config()`/`target_init()` in `target.c`. The selected `struct target` supplies `.init` to normalize ABI-sensitive type globals, then `.predefine` injects compiler-visible architecture macros. SPARC64 links back to SPARC32 through `.target_32bit`, and SPARC32 links forward through `.target_64bit`.

## Dependencies
`symbol.h` provides builtin type symbols, `target.h` provides `struct target` and global layout variables, and `machine.h` provides machine/OS constants. Predefinition helpers and option globals are supplied by the wider Sparse front end.

## Integration Points
Used by `--arch=sparc`, `--arch=sparc32`, and `--arch=sparc64` handling in `target.c`; validation architecture fixtures compare the emitted predefined macros and ABI choices.

## Risks
The file relies on process-global `sparc_version` and global ABI variables, so target initialization order matters. SunOS overrides differ from the generic SPARC defaults, and missing version initialization would affect macro names.

## Test/Build Signals
Covered indirectly by architecture/predefine validation runs and any build that references `target_sparc32`/`target_sparc64`; useful commands are Sparse validation invocations with SPARC architecture options.
