# Research: sources/rust/src/tools/rust-analyzer/crates/stdx/src/lib.rs

## Purpose
This is the public root for rust-analyzer's miscellaneous standard-library extensions. It exports modules and defines shared string, iterator, timing, process-child, and RAII helpers.

## Important APIs and Data Structures
Exports include `anymap`, `assert`, `non_empty_vec`, `panic_context`, `process`, `rand`, `thread`, `variance`, and `itertools`. Local APIs include `is_ci`, `hash_once`, `timeit`, `print_backtrace`, `TupleExt`, case conversion helpers, `replace`, indentation helpers, `equal_range_by`, `defer`, `JodChild`, `iter_eq_by`, and `slice_tails`.

## Control Flow
Most helpers are pure transformations. `timeit` returns a `defer` guard that prints elapsed time on drop. `JodChild` kills and waits for the wrapped child on drop. `replace` scans from the end to support variable-length replacement safely.

## Dependencies
It depends on standard IO/process/time utilities, optional `backtrace`, local macros and modules, and re-exported `itertools`.

## Integration Points
This file is used across rust-analyzer for formatting strings, stable cleanup, child process lifetime management, test fixture indentation, and small iterator utilities.

## Risks
`is_ci` uses `option_env!`, so it reflects compile-time environment, not runtime environment. `JodChild::drop` always kills then waits, so callers must use `into_inner` if they want to preserve a child. String case conversion behavior is copied from rustc and may need alignment with upstream changes.

## Test/Build Signals
Unit tests cover trim/dedent/indent and replace behavior. Broader use across the workspace is the main build signal.
