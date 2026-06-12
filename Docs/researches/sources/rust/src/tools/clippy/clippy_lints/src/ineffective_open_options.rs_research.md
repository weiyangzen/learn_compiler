# Research: sources/rust/src/tools/clippy/clippy_lints/src/ineffective_open_options.rs

## Purpose
This file implements `INEFFECTIVE_OPEN_OPTIONS`, detecting chained `OpenOptions` calls that use both `.write(true)` and `.append(true)` before `.open(...)`, where `.append(true)` already implies write access.

## Important APIs/Data Structures
`IneffectiveOpenOptions` is a `LateLintPass`. The logic tracks a boolean `append` flag and optional `write` span while peeling the receiver chain with `peel_hir_expr_while`.

## Control Flow
`check_expr` looks for `.open(arg)` on a receiver typed as `FsOpenOptions`, skipping macro-expanded calls. It walks backward through chained method calls, considering only non-expanded calls with a single literal `true` argument. It records `.append(true)` and computes a removable span for `.write(true)` including the preceding dot. If both are present, it suggests removing the `.write(true)` call.

## Dependencies
The module depends on diagnostic item lookup for `FsOpenOptions`, HIR method calls, literal matching, source-range mapping, expression peeling, and Clippy diagnostics.

## Integration Points
This standalone late lint targets standard library file-opening builder chains and emits a machine-applicable deletion.

## Risks
Only literal `true` arguments are recognized; constants or variables are ignored. Source-range mapping assumes normal method-call formatting with a preceding dot. Macro-expanded chains are skipped.

## Test/Build Signals
Tests should cover call order variations, `.write(false)`, nonliteral booleans, multiple `.write(true)` calls, macro expansions, non-OpenOptions builders with same method names, and formatting around the method-call dot.
