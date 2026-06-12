# Research: sources/valgrind/none/tests/mips64/const.h

## Purpose
This header centralizes deterministic integer and floating-point operand data for MIPS64 instruction tests. It provides repeatable register-like values, zero-filled arrays, and FP operand tables used by tests that need broad but stable input coverage.

## Important APIs/Data Structures
`N` is defined as 256. `reg_val1` is a 256-element constant integer table with varied bit patterns and some deliberate zero entries. `reg_val2` is a mutable 256-element `unsigned long long` table populated by `init_reg_val2()` using a recurrence seeded with `19650218UL`. `reg_val_zero` is a mutable zero table initialized by `init_reg_val_zero()`. `MAX_ARR` is 24 and sizes the floating-point operand sets. `NaN` is defined as `0.0/0.0`. The FP data tables include `fr_d`, `fs_d`, `ft_d`, `fr_f`, `fs_f`, `ft_f`, plus integer conversion sources `fs_w` and `fs_l`.

## Control Flow
The header has no top-level control flow beyond the two initializer functions. Consumers include it, call `init_reg_val2()` or `init_reg_val_zero()` when they need initialized mutable arrays, and then iterate over the constant tables to feed inline-assembly instruction cases.

## Dependencies
There are no included headers in this file. It depends on C integer and floating-point literal semantics, the target width of `unsigned long`, and consumers providing a single-definition context because the header defines objects and functions rather than declaring them `extern` or `static`.

## Integration Points
The header integrates with MIPS64 instruction-test C files that need common operand streams. It avoids regenerating expected data in each test and gives related tests the same bit-pattern coverage for GPR and FPU instructions.

## Risks
Because this header defines storage directly, including it in multiple linked translation units would create duplicate definitions. The generated recurrence in `init_reg_val2()` depends on `unsigned long` width, so cross-ABI assumptions can change high bits. The `NaN` macro relies on floating-point division semantics and may interact with compiler flags that alter FP exception or constant-folding behavior.

## Test/Build Signals
A build signal is successful compilation of each consumer with exactly one inclusion path for this header. Runtime signals are consumers producing stable output from the constant arrays and successful initialization before mutable arrays are used.
