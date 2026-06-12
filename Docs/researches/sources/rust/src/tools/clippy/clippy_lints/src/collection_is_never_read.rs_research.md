# Research: sources/rust/src/tools/clippy/clippy_lints/src/collection_is_never_read.rs

## Purpose
This file implements `COLLECTION_IS_NEVER_READ`, warning when a local collection is modified or accessed but never queried for its contents or return values.

## Important APIs/data structures
`match_acceptable_type` recognizes standard collection diagnostic names plus `String`. `has_no_read_access` walks expressions in the enclosing block and tracks whether the local is accessed and whether any access counts as a read.

## Control flow
`check_local` considers simple binding patterns with acceptable collection types. It finds the enclosing block and scans all expressions. Assignments to the local are not reads. Official non-local methods used as statements or returning unit are treated as non-reads unless closure arguments read their parameters. Any other access is treated as a read and stops the scan. A local with accesses but no reads is linted.

## Dependencies
It depends on rustc HIR locals, patterns, parent nodes, expression visitors, lang item `String`, Clippy block lookup, diagnostic-name symbols, and diagnostics.

## Integration points
It is a standalone late local lint. It relies on type diagnostics for standard collections and on parent-node context to classify reads.

## Risks
Classifying method calls as reads or writes is heuristic. Extension trait methods are treated conservatively as reads if local, but official methods with side effects and unit return can still be subtle. Closures are only checked simply.

## Test/build signals
Tests should cover vectors/maps/sets/strings, mutation-only methods, reads through iteration/indexing/len-like calls, assignments, extension traits, closure arguments like `retain`, no-access locals, and false-positive-prone method chains.
