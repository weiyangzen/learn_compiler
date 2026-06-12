# Research: sources/newlib-cygwin/libgloss/bfin/include/builtins.h

## Purpose
This header provides VisualDSP-style Blackfin builtin and short-name wrappers implemented with GCC inline assembly and compiler builtins.

## Important APIs/Data Structures
It defines low-level macros such as `__builtin_NOP`, `__builtin_cli`, `__builtin_sti`, `__builtin_idle`, `__builtin_raise`, `__builtin_excpt`, `__builtin_prefetch`, `__builtin_flush`, `__builtin_flushinv`, `__builtin_iflush`, `__builtin_csync`, and `__builtin_ssync`. When short names are enabled, it provides inline wrappers or macros including `NOP`, `cli`, `sti`, `idle`, `raise_intr`, `excpt`, `prefetch`, `flushinv`, `flush`, `iflush`, `csync`, and `ssync`.

## Control Flow
The header has no standalone control flow. Including it conditionally defines inline functions based on feature macros such as `__NO_BUILTIN`, `__NO_SHORTNAMES`, `__SPECIFIC_NAMES`, `__ENABLE_*`, and `__DISABLE_*`. The generated functions directly execute Blackfin instructions or GCC Blackfin builtins.

## Dependencies
It relies on Blackfin GCC inline assembly syntax and builtins such as `__builtin_bfin_csync()` and `__builtin_bfin_ssync()`. It also contains optional MISRA diagnostic pragmas and C++ `extern "C"` guards.

## Integration Points
`ccblkfn.h` includes this header, and application code can include it directly for processor instruction helpers. Cache and interrupt code depends on these wrappers matching hardware semantics.

## Risks
The header defines names that may collide with compiler builtins or application symbols unless disabling macros are used. Inline assembly constraints are target-specific. Some synchronization wrappers have anomaly-related behavior expectations that may differ across silicon revisions.

## Test/Build Signals
Preprocessor tests should cover default short names, `__NO_SHORTNAMES`, `__SPECIFIC_NAMES`, and C++ inclusion. Compile tests should verify representative wrappers emit valid Blackfin instructions.
