# Research: sources/rust/src/tools/rust-analyzer/crates/ide-diagnostics/src/handlers/missing_lifetime.rs

## Purpose
This handler reports paths that require an explicit lifetime argument but omit it.

## Important APIs/Data Structures
`missing_lifetime` consumes `hir::MissingLifetime` and emits rustc hard error `E0106`.

## Control Flow
The handler directly constructs a diagnostic at `d.generics_or_segment` with message `missing lifetime specifier`. It does not mark the diagnostic stable locally and does not attach a fix.

## Dependencies
It depends on crate diagnostic helpers and HIR lifetime diagnostic data.

## Integration Points
HIR type lowering determines when lifetime elision is forbidden or impossible. This renderer reports the issue in fields, bounds, defaults, aliases, and const parameter types.

## Risks
The lack of a fix means the handler avoids guessing a named lifetime or `'_`. Some contexts, such as function traits, intentionally avoid diagnostics. A FIXME notes generic-default-forbidden could also be emitted in one regression case.

## Test/Build Signals
Tests cover struct fields, trait bounds, generic defaults, type aliases, const parameter types, function traits, and regressions for nested generic/lifetime cases.
