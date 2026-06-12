# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/tests/overly_long_real_world_cases.rs

## Purpose
This file stores an intentionally large real-world regression fixture for diagnostics. The active test, `tracing_infinite_repeat`, preserves a minimized-enough reproduction of a tracing macro expansion scenario that previously risked excessive or repeated diagnostics.

## Important APIs/data structures
The file imports `check_diagnostics_with_disabled` from the diagnostics test harness. The fixture defines multiple virtual files and crates using rust-analyzer fixture syntax: a `core` crate with builtin macros, `tracing_core`, `tracing`, and a final `ra_test_fixture` crate. The fixture contains many `macro_rules!` definitions modeling tracing's span/event/field macros and a final `tracing::error!()` call.

## Control flow
The test passes the full fixture to `check_diagnostics_with_disabled` and disables expected or irrelevant diagnostics including `E0432`, `E0282`, `inactive-code`, `unresolved-macro-call`, `syntax-error`, and `macro-error`. The harness then runs full diagnostics over all virtual files and expects no remaining annotations. The effective control-flow being tested is macro expansion plus diagnostics traversal through nested tracing macro definitions.

## Dependencies
The fixture depends on the test harness and on rust-analyzer fixture parsing conventions such as `//- /file.rs crate:name deps:...` and `//- minicore: fn`. Semantically, it exercises diagnostics infrastructure that interacts with macro expansion, builtin macros, module/crate dependencies, and disabled diagnostic filtering.

## Integration points
This is integrated through `mod overly_long_real_world_cases` in `tests.rs`. It protects the public `full_diagnostics` path under a large macro-heavy input, especially the interaction between HIR diagnostics, syntax diagnostics, macro diagnostics, and filtering.

## Risks
Because the fixture is very large and not fully minimized, it is harder to see exactly which macro arm or diagnostic phase is responsible when it fails. The disabled list can mask unrelated regressions in the same fixture. Large macro-heavy fixtures can also be slow, so they may affect test runtime or be skipped indirectly if the surrounding test configuration changes.

## Test/build signals
The signal is the single `tracing_infinite_repeat` test passing without unexpected diagnostics or runaway behavior. A failure indicates either a new diagnostic escaping the disabled list, a fixture parsing/expansion change, or a performance/recursion regression in macro-related diagnostics.
