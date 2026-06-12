# Research: sources/rust/tests/ui/stack-probes/aarch64-unknown-uefi-chkstk-98254.rs

## Purpose
This UI test captures target stack probing support for `aarch64-unknown-uefi-chkstk-98254`. The leading source comment states: ! Regression test for #98254, missing `__chkstk` symbol on `aarch64-unknown-uefi`. The file is intentionally small and focuses on compiler behavior at compile time.

## Important APIs/Data Structures
Declared Rust items include 2 functions. Key names: `function panic_handler`, `function main`.

## Control Flow
Execution, when the test reaches runtime, starts in `main`. `main` coordinates calls or expressions involving `panic_handler`. Loop constructs are present, so region/drop/lint behavior may depend on repeated block scopes.

## Dependencies
The source has no explicit external crate or `use` dependency beyond the language prelude and test harness. Crate-level or lint attributes affect compilation: `no_std`.

## Integration Points
This is a standalone UI test source consumed directly by the Rust compiletest harness. The expected contract is successful checking/building without requiring runtime behavior.

## Risks
The main risk is diagnostic drift: compiler wording or source-span selection may change while preserving the intended behavior.

## Test/Build Signals
No explicit compiletest mode directive is present; default UI-test behavior applies. There are no inline expected-error markers in this source; success/failure is inferred from directives and compiletest defaults.
