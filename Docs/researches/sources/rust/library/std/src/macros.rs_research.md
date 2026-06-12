# Research: sources/rust/library/std/src/macros.rs

## Purpose
This file defines standard-library macros that are not solely compiler/core built-ins: `panic!`, `print!`, `println!`, `eprint!`, `eprintln!`, `dbg!`, the hidden `repetition_utils!`, and unstable `hash_map!`.

## Important APIs and Data Structures
- `panic!` is declared as a compiler built-in macro with `#[rustc_builtin_macro(std_panic)]` and edition-sensitive expansion.
- `print!` and `println!` send formatted output to `crate::io::_print`.
- `eprint!` and `eprintln!` send formatted output to `crate::io::_eprint`.
- `dbg!` prints source location, expression text, and `Debug` output, then returns the evaluated value.
- `repetition_utils!(@count ...)` is a hidden helper used to count macro repetitions at compile time.
- `hash_map!` constructs a `HashMap` using `with_capacity` and repeated `insert`.

## Control Flow
Macro expansion is the main flow. `println!` and `eprintln!` have empty-argument arms that delegate to `print!("\n")` or `eprint!("\n")`; other arms use `format_args_nl!`. `dbg!` has separate arms for no arguments, one expression, and multiple expressions; the single-expression arm uses `match` to evaluate once, avoid lifetime extension problems, print by `Debug`, and return the original value. `hash_map!` either creates an empty map or computes capacity from repeated keys and inserts every key/value pair.

## Dependencies
The macros depend on crate-root `format_args!`, `format_args_nl!`, `file!`, `line!`, `column!`, `stringify!`, `fmt::Debug`, `io::_print`, `io::_eprint`, and `collections::HashMap`. Several are marked with `allow_internal_unstable` to use unstable internals while presenting stable macro APIs.

## Integration Points
These macros are exported at the standard library crate root via `#[macro_export]` and loaded from `lib.rs` with `#[macro_use] mod macros;`. Diagnostic-item attributes allow the compiler to recognize important macros. The print-family macros integrate with stdio internals; `dbg!` integrates with formatting and source-location built-ins; `hash_map!` integrates with collections internals.

## Risks
- Macro hygiene and `$crate` paths are critical for downstream use from any crate.
- `dbg!` is sensitive to temporary lifetime and drop-order behavior, which is why its implementation uses `match`.
- Print macros panic on write errors; changes could alter stable observable behavior.
- `hash_map!` capacity counting evaluates repetition tokens structurally but must not evaluate expressions during counting.
- `panic!` is compiler-coupled and edition-sensitive.

## Test/Build Signals
`sources/rust/library/std/src/macros/tests.rs` checks `dbg!` temporary and borrow lifetime regressions. Additional signals come from rustdoc examples, compiler macro diagnostics, standard library tests, and downstream compile tests for exported macro hygiene.
