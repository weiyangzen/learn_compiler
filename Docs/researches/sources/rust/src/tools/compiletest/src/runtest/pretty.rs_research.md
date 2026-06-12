# Research: sources/rust/src/tools/compiletest/src/runtest/pretty.rs

## Purpose
This module implements pretty-printer tests. It verifies either exact pretty output against a specified file or convergence across repeated pretty-printing, then typechecks the resulting source unless comparison-only mode is requested.

## Important APIs/Data Structures
- `TestCx::run_pretty_test` is the mode entry point.
- `ReadFrom::Path` and `ReadFrom::Stdin` drive first-round and later-round pretty-printing.
- `ProcRes` carries pretty-printer command output.
- Test properties `pp_exact`, `pretty_mode`, and `pretty_compare_only` control behavior.

## Control Flow
The runner chooses one round for exact comparison or two rounds for convergence. It reads the original source, pretty-prints from file on round zero, then from stdin for later rounds. It selects expected output from the exact file or previous round, strips carriage returns for exact mode, compares or blesses, and finally typechecks the actual pretty output unless told to compare only.

## Dependencies
The file depends on `std::fs` and shared `print_source`, `compare_source`, and `typecheck_source` helpers in `runtest.rs`.

## Integration Points
It is dispatched by `TestMode::Pretty`. Command construction goes through the central rustc path with `-Z unpretty=<mode>` and normal aux handling.

## Risks
- Bless mode can rewrite either the exact expected file or the source file itself.
- Exact mode normalizes CR but convergence mode does not use the same line-ending adjustment.
- Typechecking pretty output depends on aux paths and revision flags matching the original test context.

## Test/Build Signals
Passing pretty tests have successful pretty-printing commands, matching expected/converged output, and successful typechecking of the final source unless `pretty_compare_only` is set.
