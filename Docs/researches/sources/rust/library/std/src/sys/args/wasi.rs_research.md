# Research: sources/rust/library/std/src/sys/args/wasi.rs

## Purpose
Implements command-line arguments for WASI preview 2 and preview 3 using the component-model environment API.

## Important APIs/Data Structures
Conditionally aliases `wasip2` or `wasip3` as `wasi`, re-exports common `Args`, and defines `args()`.

## Control Flow
`args()` calls `wasi::cli::environment::get_arguments()`, converts each returned string into `OsString`, collects into a vector, and wraps it in `Args::new`.

## Dependencies
Depends on `wasip2` or `wasip3` crates selected by `target_env`, plus common `Args`.

## Integration Points
Selected by `args/mod.rs` for `target_os = "wasi"` with `target_env` p2 or p3.

## Risks
The implementation assumes WASI p2/p3 arguments are Unicode strings suitable for direct `OsString` conversion. It is separate from WASI p1 raw byte parsing.

## Test/Build Signals
Build signal is `target_env = "p2"` or `"p3"`. Runtime tests should compare host-provided WASI arguments with iterator output.
