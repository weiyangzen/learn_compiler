# Research: sources/rust/library/proc_macro/src/bridge/symbol.rs

## Purpose
Implements the client-side symbol interner used for proc_macro identifiers and symbol serialization.

## Important APIs/Data Structures
Defines non-Send/non-Sync `Symbol(NonZero<u32>)`, methods `new`, `new_ident`, `with`, `invalidate_all`, ASCII identifier validation helpers, encode/decode impls, thread-local `INTERNER`, and internal `Interner` with `Arena`, `FxHashMap`, string table, and `sym_base` generation offset.

## Control Flow
`new` interns strings in the thread-local interner, reusing existing symbols. `new_ident` fast-path validates ASCII identifiers locally and calls the server for non-ASCII normalization/validation. `with` resolves a symbol to a string while the interner is valid. `invalidate_all` clears maps and arena and advances `sym_base` so old symbols become invalid.

## Dependencies
Depends on `arena.rs`, `fxhash.rs`, `client::Methods` for non-ASCII identifier validation, bridge encode/decode traits, and `NonZero<u32>`.

## Integration Points
Used by token `Ident` and `Literal` bridge structures, client APIs that create identifiers, and server-side symbol encode/decode through `MarkedSymbol`.

## Risks
Use-after-invalidation intentionally panics. The `'static` string references in the interner are arena-owned and must never escape beyond controlled access. ASCII fast-path must match rustc identifier rules for all ASCII cases including raw identifier restrictions.

## Test/Build Signals
Identifier creation, literal/string round-trips, and symbol use across proc_macro expansion exercise this module. Failures appear as invalid identifier panics, use-after-free panics, or mismatched symbol strings.
