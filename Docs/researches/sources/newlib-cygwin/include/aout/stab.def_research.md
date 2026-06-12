# Research: sources/newlib-cygwin/include/aout/stab.def

## Purpose
This file is a macro-definition table for DBX/STABS debug symbol codes. It is intended to be included by another header after defining `__define_stab` and `__define_stab_duplicate`, allowing the same table to generate enums, names, or other metadata.

## Important APIs/Data Structures
The file does not declare C objects directly. Its API is the repeated invocation of `__define_stab(NAME, CODE, STRING)` and `__define_stab_duplicate(NAME, CODE, STRING)`. Entries include common symbols such as `N_GSYM`, `N_FUN`, `N_STSYM`, `N_LCSYM`, `N_RSYM`, `N_SLINE`, `N_SO`, `N_LSYM`, `N_BINCL`, `N_SOL`, `N_PSYM`, `N_LBRAC`, `N_RBRAC`, and `N_LENG`. Duplicate-code entries include `N_BROWS` sharing `0x48` and `N_MOD2` sharing `0x50`.

## Control Flow
There is no standalone control flow. The including file controls expansion by defining the two macros. `stab_gnu.h`, for example, expands the table into enum constants.

## Dependencies
This file depends on the includer to define `__define_stab` and `__define_stab_duplicate` before inclusion. It also assumes the includer can tolerate duplicate code values when using the duplicate macro.

## Integration Points
It is used by GNU STABS consumers to centralize debug-code assignments. The extensive comments document how debuggers, linkers, and object formats interpret each stab's `n_type`, `n_desc`, `n_value`, and name fields.

## Risks
The file intentionally contains overlapping numeric codes for historical formats. Consumers that require one-to-one code mappings need special duplicate handling. Because this is a `.def` include fragment, including it without macro definitions produces invalid C.

## Test/Build Signals
The main build signal is successful inclusion through `stab_gnu.h` or another macro wrapper. Table-generation tests should verify that duplicate entries are represented intentionally and that generated names or enum values match the documented numeric matrix.
