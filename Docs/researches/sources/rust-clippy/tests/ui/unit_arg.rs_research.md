# Research: sources/rust-clippy/tests/ui/unit_arg.rs

## Purpose

This UI test covers `clippy::unit_arg` for calls that pass unit-producing expressions into generic or unit parameters, including methods, macros, question-mark flow, and intentionally overlapping suggestions.

## Important APIs/Data Structures

Primary lint surface: `clippy::unit_arg`, `clippy::let_unit_value`, `clippy::needless_question_mark`, `clippy::never_loop` and related diagnostics. Functions: `foo`, `foo3`, `bar`, `baz`, `do_it`, `do_it`, `do_it`, `bad`, and 10 more. Structs: `Bar`, `A`, `B`. Traits: `Tr`. Macros: `mac`. Modules: `issue_2945`. Imports and extern crates include `proc_macros`, `proc_macros::with_span`, `std::fmt::Debug`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `issue_2945` isolate issue regressions and non-lint cases; macros `mac` create expansion-boundary cases; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 13 `//~` annotations.

## Dependencies

UI directives/features: `aux-build: proc_macros.rs`, `no-rustfix: overlapping suggestions`. Code dependencies are local/std paths or listed extern crates: `proc_macros`, `proc_macros::with_span`, `std::fmt::Debug`. Auxiliary proc-macro crates are used only where the file declares them.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unit_arg.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; proc-macro spans must be preserved so diagnostics do not target generated code incorrectly; unsafe code and raw pointers make automatic suggestions higher risk; the fixture explicitly disables rustfix, so suggestions may overlap or be intentionally non-machine-applicable.

## Test/Build Signals

Important signals: auxiliary crate build; rustfix disabled; 13 expected diagnostic annotations. Most common expected diagnostics: `unit_arg` (13). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
