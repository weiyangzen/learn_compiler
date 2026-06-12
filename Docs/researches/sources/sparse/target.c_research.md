# Research: sources/sparse/target.c

## Purpose
Centralizes Sparse's active target state, default ABI type widths, architecture/OS parsing, target descriptor selection, and final target initialization.

## Important APIs/Data Structures
Exports global type symbols and layout variables declared in `target.h`, the active `arch_target`, and functions `target_parse()`, `target_os()`, `target_config()`, and `target_init()`. The target table maps `enum machine` values to `struct target` descriptors.

## Control Flow
Startup parses architecture names with optional 32/64 suffixes, parses OS names, installs a descriptor with `target_config()`, then `target_init()` rewrites global ABI defaults for LP32, x32, LLP64, or LP64. It follows target override pointers, promotes PIE to PIC, applies target wchar/wint/long-double/alignment fields, calls target-specific init, and honors `-msize-long` and `-fshort-wchar`.

## Dependencies
`symbol.h` supplies builtin ctype symbols, `target.h` supplies the descriptor contract, and `machine.h` supplies architecture, OS, and bitness enums. It also depends on option globals such as `arch_m64`, `fpic`, `fpie`, `funsigned_char`, `arch_msize_long`, and `fshort_wchar`.

## Integration Points
All parser, evaluator, preprocessor, and validation code observes these globals for target-specific sizeof, alignment, typedef, and macro behavior.

## Risks
The file mutates process-global state, so repeated initialization with different targets can leak earlier choices unless all affected globals are reset. Architecture suffix parsing assumes 32/64 variants are adjacent enum values for families with variable bitness.

## Test/Build Signals
Architecture fixtures, ABI integer tests, short-wchar tests, and any validation that uses `--arch`, `-m32`, `-m64`, `-mx32`, or OS-specific options exercise this file.
