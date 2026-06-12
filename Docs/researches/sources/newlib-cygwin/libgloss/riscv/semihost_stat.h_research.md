# Research: sources/newlib-cygwin/libgloss/riscv/semihost_stat.h

## Purpose
Declares shared semihost stat helpers used by path and descriptor stat wrappers.

## Important APIs/Data Structures
Declares `__stat_common(int, struct stat *)`, `_open`, and `_close`.

## Control Flow
No runtime flow is defined in the header; `_stat` opens a file, calls `__stat_common`, and closes it, while `_fstat` calls the common helper directly.

## Dependencies
Depends on `semihost-sys_stat_common.c` and newlib `struct stat`.

## Integration Points
Included by RISC-V semihost stat-family sources.

## Risks
Shared helpers must preserve descriptor ownership: path-stat callers close temporary descriptors, but fstat callers must not.

## Test/Build Signals
Semihost `_stat` and `_fstat` tests on the same file should produce consistent metadata.
