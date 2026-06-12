# Research: sources/rust/src/tools/clippy/clippy_lints/src/endian_bytes.rs

## Purpose
Defines the `BIG_ENDIAN_BYTES`, `HOST_ENDIAN_BYTES`, and `LITTLE_ENDIAN_BYTES` restriction lints. They flag primitive integer byte-order conversions such as `to_be_bytes`, `to_ne_bytes`, `to_le_bytes`, and their `from_*_bytes` associated functions when a project wants to ban one endian policy.

## Important APIs/Data Structures
`EndianBytes` is a `LateLintPass`. `LintKind` maps each endian family to its lint and symbol names, while `Prefix` distinguishes `to_*` methods from `from_*` functions. Symbol arrays hold the `from_` and `to_` names for host, little, and big endian.

## Control Flow
`check_expr` recognizes method calls with no arguments and associated function calls resolved through `qpath_res`. It skips external macros, requires a primitive receiver/type, and delegates to `maybe_lint_endian_bytes`. The helper selects the matching lint and builds context-aware help based on which sibling endian lints are allowed at the expression.

## Dependencies
Uses `clippy_utils::diagnostics::span_lint_and_then`, `is_lint_allowed`, symbol helpers, HIR expression kinds, rustc type information, and `LintContext` for source maps.

## Integration Points
Registered as a late lint pass over expressions. Suggestions are advisory help rather than code replacements and depend on local lint allow/deny state.

## Risks
Name matching relies on primitive-type filtering to avoid unrelated functions. Help text has subtle branching around lint allowances and may be confusing if multiple restriction lints are configured together.

## Test/Build Signals
Tests should cover method and associated-function forms, all endian families, primitive-only matching, macro suppression, and help behavior when alternate endian lints are allowed or disallowed.
