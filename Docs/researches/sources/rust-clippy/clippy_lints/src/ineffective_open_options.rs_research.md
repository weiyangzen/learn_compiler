# Research: sources/rust-clippy/clippy_lints/src/ineffective_open_options.rs

## Purpose
`ineffective_open_options.rs` implements `INEFFECTIVE_OPEN_OPTIONS`. It detects `std::fs::OpenOptions` builder chains that call both `.write(true)` and `.append(true)`, where `append(true)` already implies write access.

## Important APIs/data structures
The pass is a stateless `IneffectiveOpenOptions` declared with `declare_lint_pass`. It relies on method-call HIR matching, `MaybeDef`, `sym::FsOpenOptions`, and span range helpers to remove the full `.write(true)` call including the preceding dot.

## Control flow
`check_expr` starts at an `.open(...)` method call whose receiver has diagnostic type `FsOpenOptions`. It walks the chained receiver expression with `peel_hir_expr_while`, looking for non-expanded single-argument method calls with literal `true`. It records whether `.append(true)` appears and stores the adjusted span for `.write(true)`. If both are found, it emits a machine-applicable empty replacement for the write call.

## Dependencies
The lint depends on rustc HIR method calls, literal parsing, Clippy expression peeling helpers, source span mapping, and diagnostic suggestion support.

## Integration points
`lib.rs` registers it as a late pass near other file and API misuse lints. It specifically targets the standard `OpenOptions` diagnostic item, so custom builder APIs are outside scope.

## Risks
The chain walker only understands direct builder-style method calls. It ignores values hidden behind variables or non-literal booleans. Span adjustment depends on source text containing the dot before `write`.

## Test/build signals
Tests should cover both call orders, false arguments, expanded code, non-OpenOptions receivers, comments/formatting around `.write(true)`, and chains with extra builder methods. Build signals include HIR method call shape and source range helper changes.
