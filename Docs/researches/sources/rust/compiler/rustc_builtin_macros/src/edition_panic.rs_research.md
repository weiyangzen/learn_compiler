# Research: sources/rust/compiler/rustc_builtin_macros/src/edition_panic.rs

## Purpose
Implements edition-aware expansion for `panic!` and `unreachable!`, selecting 2015-compatible or 2021-compatible internal panic macros.

## Important APIs/Data Structures
- `expand_panic` selects `panic_2015` or `panic_2021`.
- `expand_unreachable` selects `unreachable_2015` or `unreachable_2021`.
- Shared `expand` builds a macro call to `$crate::panic::<selected>!(...)`.
- `use_panic_2021` walks expansion data to determine the effective edition.

## Control flow
The public expanders choose the internal macro symbol with `use_panic_2021`, then call `expand`. `expand` applies call-site context, constructs a `$crate::panic::<macro>` path, preserves the original token stream as parenthesized arguments, and returns an eager expression macro call. `use_panic_2021` climbs out of expansions marked `allow_internal_unstable(edition_panic)` so it uses the user's relevant call-site edition rather than the definition's edition.

## Dependencies
Uses rustc AST macro-call structures, token delimiters, `ExtCtxt`, span edition data, `Edition`, and symbols.

## Integration points
Used by builtin `panic!`, `unreachable!`, and by `assert!` indirectly through `use_panic_2021`. It bridges language edition behavior with library panic macro implementations in core/std.

## Risks
Edition determination through expansion contexts is subtle; stopping at the wrong frame changes panic formatting semantics. `$crate` must refer to the exporting core/std crate. Token preservation is important because the inner panic macro performs its own parsing.

## Test/build signals
Tests should cover panic/unreachable behavior in 2015/2018/2021 editions, calls from macros with `allow_internal_unstable(edition_panic)`, assert integration, no-std/core paths, and formatting differences between panic editions.
