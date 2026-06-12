# Research: sources/rust-clippy/tests/ui-toml/print_macro/print_macro.rs

## Purpose
UI-TOML fixture that exercises Clippy behavior under the local `clippy.toml` configuration for this test directory; directly names Clippy lints such as `print_stdout`, and `print_stderr`.

## Important APIs/Data Structures
functions: `foo`, `foo1`, and `foo3`; macro invocations/definitions: `print!`, and `eprint!`; crate/item attributes include `warn(clippy::print_stdout)`, `warn(clippy::print_stderr)`, `test`, and `cfg(test)`.

## Control Flow
helper functions provide alternate lint contexts, generic signatures, trait methods, or suppression cases.

## Dependencies
uses cfg gates `test`.

## Integration Points
compile-test directives are embedded, including `//@compile-flags: --test`, `//~^ print_stdout`, and `//~^ print_stderr`; runs with a colocated `clippy.toml` or inherited UI-TOML fixture configuration; integrates with Clippy UI testing through expected diagnostics, revisions, and stderr normalization.

## Risks
renaming or reclassifying the referenced lint names would require fixture and expected-output updates; configuration key defaults or TOML parsing changes can change whether diagnostics are emitted; small syntax edits may intentionally affect exact diagnostic spans and suggestion applicability.

## Test/Build Signals
the `//@` and `//~` comments are compile-test signals for revisions, auxiliary builds, and diagnostic expectations; crate-level lint attributes configure which Clippy or rustc diagnostics should be active; passing behavior is checked by the Clippy UI-TOML test harness using this source plus directory configuration; source size is 331 bytes across 22 lines.
