# Research: sources/rust-clippy/clippy_lints/src/collection_is_never_read.rs

## Purpose
This file implements `COLLECTION_IS_NEVER_READ`, a nursery lint that reports local collection bindings that are accessed only through writes or unused mutating operations, never through a read.

## Important APIs and Data Structures
- `CollectionIsNeverRead` is a stateless late lint pass.
- `check_local` starts analysis for each `let` binding.
- `match_acceptable_type` limits the lint to standard collection-like types and `String`.
- `has_no_read_access` walks the enclosing block and tracks whether the local is accessed and whether any access is a read.

## Control Flow
For each local binding, the pass requires a simple binding pattern, an acceptable collection type, an enclosing block, and no read access. The block visitor ignores occurrences that are not the target local. Assignments to the binding itself are not reads. Method calls with the local as receiver are treated as non-read if the method is non-local, official, returns unit or has an unused return value, unless closure arguments read their parameter. Any other access counts as a read and stops analysis.

## Dependencies
The file uses `clippy_utils` for diagnostics, enclosing block lookup, diagnostic type names, expression visiting, and symbols. It depends on rustc HIR local bindings, expressions, bodies, nodes, patterns, and `LangItem::String`.

## Integration Points
This standalone late lint pass runs on local statements. It relies on rustc type checking to identify collection diagnostic names and method definitions. It intentionally leaves completely unused bindings to other lints.

## Risks
The read/write classification is heuristic. Extension trait methods are treated conservatively as reads because they may have side effects. Official methods returning unit may still observe data internally, while some methods returning non-unit may not semantically read user data. Closure analysis only checks the first parameter, which is a simplification.

## Test and Build Signals
Tests should cover collection initialization, mutation-only method calls, reads through iteration or indexing, reassignment, closure-consuming methods like `retain`, extension traits, `String`, and unused locals. Build signals include diagnostic item name changes for collections and HIR visitor API drift.
