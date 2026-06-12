# Research: sources/rust/src/tools/clippy/clippy_lints/src/set_contains_or_insert.rs

## Purpose
Implements `SET_CONTAINS_OR_INSERT`, detecting `if !set.contains(&value) { set.insert(value); }` patterns for `HashSet` and `BTreeSet`.

## Important APIs/Data Structures
`OpExpr` stores receiver, value, and span for contains/insert calls. `try_parse_op_call` parses method calls through optional negation, borrows, and derefs. `find_insert_calls` traverses the then-branch looking for matching inserts.

## Control Flow
`check_expr` recognizes `if` expressions, parses the condition as a `contains` call on a set, and searches the body for a matching `insert`. Search stops without linting if the set is mutated before the matching insert.

## Dependencies
Uses Clippy higher-level `if` parsing, `SpanlessEq`, expression traversal, HIR peeling helpers, diagnostic item checks for set types, and rustc typeck for mutable pointer detection.

## Integration Points
Late expression lint for standard collection APIs. It emits spans for both the `contains` and `insert` calls but does not currently provide a rewrite.

## Risks
The known false-positive risk is expensive or impossible cloning when `contains` borrows but `insert` must own. Mutation detection is heuristic and type-based.

## Test/Build Signals
Tests should cover `HashSet`/`BTreeSet`, negated contains, borrowed/dereferenced values, matching and non-matching insert values, mutations before insert, nested expressions, macro spans, and clone-sensitive examples.
