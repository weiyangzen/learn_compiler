# Research: sources/valgrind/memcheck/tests/x86-linux/scalar.h

## Purpose
This header centralizes the x86 Linux scalar syscall test harness utilities. It gives small test programs common syscall numbering, raw syscall declaration, output formatting, and assertion macros.

## Important APIs and Data Structures
The important interfaces are macros: `GO` prints a canonical test section header; `SY` aliases `res = syscall`; `FAIL`, `SUCC`, and `SUCC_OR_FAIL` encode coarse result expectations; `SUCC_OR_WSL_FAIL` handles WSL-specific failures; `FAILx` and `SUCC_OR_FAILx` validate errno. It includes Valgrind's x86 Linux syscall numbers via `vki-scnums-x86-linux.h`.

## Control Flow
The header has no runtime flow itself. Included test files set up a `res` variable and call `GO`, `SY`, then an assertion macro. `FAILx` and `SUCC_OR_FAILx` contain local control flow that checks `errno`, prints a diagnostic on mismatch, and exits.

## Dependencies
It depends on C library headers for `errno`, `fcntl`, `stdio`, `stdlib`, `syscall`, `stat`, `ptrace`, `types`, and `mman`. It manually declares `syscall` because the vki syscall header precludes normal `<unistd.h>` inclusion in this harness.

## Integration Points
All x86-linux scalar syscall tests include this header, so its output format and assertion semantics are part of the expected test contract. The `in_WSL` variable referenced by `SUCC_OR_WSL_FAIL` must exist in callers that use that macro.

## Risks
Macro-based control hides variable requirements (`res`, sometimes `in_WSL`) and can make side effects easy to miss. The raw `syscall` declaration and Linux x86 syscall constants are platform-specific.

## Test/Build Signals
Successful users compile when `res` is in scope and output exactly the section format expected by stderr filters. Errno-specific failures print `Expected error ...` and exit with status 1.
