# Research: sources/rust-clippy/clippy_lints/src/non_octal_unix_permissions.rs

## Purpose
Warns when decimal-looking integer literals are passed to Unix permission APIs that expect mode bits, recommending octal literals such as `0o644`.

## Important APIs/Data Structures
Defines `NON_OCTAL_UNIX_PERMISSIONS`. `show_error` builds a `0o...` suggestion from the literal source text.

## Control Flow
`check_expr` recognizes method calls on `std::fs::OpenOptions`, `std::fs::DirBuilder`, and `std::fs::Permissions` for `mode`/`set_mode`, plus `PermissionsExt::from_mode` function calls. It requires a literal argument in the same context as the call and source text not starting with `0o` or `0b`, then emits a machine-applicable octal-prefix suggestion.

## Dependencies
Uses HIR call/method expressions, typeck ADT diagnostic names, diagnostic item lookup, span source-text checks, and Clippy symbols.

## Integration Points
Targets Unix extension APIs through rustc diagnostic names, so it is robust to imported paths and method syntax.

## Risks
The suggestion prefixes the existing digits, which is correct for common accidental decimal notation but not for arbitrary expressions or already hex literals. Binary literals are skipped.

## Test/Build Signals
Tests should cover method and function forms, imported traits, decimal/octal/binary/hex literals, macros, permissions types, and rustfix output.
