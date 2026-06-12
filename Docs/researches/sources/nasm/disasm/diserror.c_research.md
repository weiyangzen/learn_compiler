# Research: sources/nasm/disasm/diserror.c

## Purpose
`diserror.c` provides minimal standalone error and usage support for `ndisasm`, avoiding the full assembler error subsystem while satisfying symbols declared in `error.h` and `disasm.h`.

## Important APIs/Data Structures
- `usage()` prints ndisasm command-line help to `stderr`.
- `nasm_verror(...)` prints a formatted diagnostic and exits for fatal-or-stronger severities.
- `nasm_verror_critical(...)` delegates to `nasm_verror()` and then aborts for compiler no-return correctness.
- `warning_state[NUM_WARNINGS]` is defined to satisfy warning-state references from included NASM infrastructure.

## Control Flow
`usage()` emits a fixed help string. `nasm_verror()` masks the supplied severity with `ERR_MASK`, writes the message via `vfprintf`, and maps fatal severities to process exit codes. `nasm_verror_critical()` is a no-return wrapper.

## Dependencies
It includes `compiler.h`, `error.h`, and `disasm.h`. The severity constants and `fatal_func` annotations come from the shared error/compiler headers.

## Integration Points
`ndisasm.c` calls `usage()` for help or missing filename cases. Shared NASM utility code linked into ndisasm can call `nasm_verror()` or warning machinery without requiring the assembler's full diagnostic implementation.

## Risks
This stub intentionally omits source-location formatting, warning policy, and cleanup behavior from the assembler error module. Code linked into ndisasm must not rely on advanced error holding or final reports.

## Test/Build Signals
Build success confirms that all required error symbols are provided for ndisasm. CLI tests for `-h`, invalid options, and fatal utility errors validate user-visible behavior.
