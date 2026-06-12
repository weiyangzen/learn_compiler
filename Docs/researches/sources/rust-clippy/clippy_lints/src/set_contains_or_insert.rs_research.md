# Research: sources/rust-clippy/clippy_lints/src/set_contains_or_insert.rs

## Purpose
This file implements `SET_CONTAINS_OR_INSERT`, which detects `if !set.contains(&value) { set.insert(value); }`-style patterns where the boolean result of `insert` could replace the contains check.

## Important APIs/Data Structures
`OpExpr` stores a parsed receiver, value, and operation span. `try_parse_op_call` parses `contains` or `insert` calls on `HashSet` or `BTreeSet`. `find_insert_calls` searches a then-branch for a matching insert, and `is_set_mutated` detects intervening set mutation.

## Control Flow
`check_expr` looks for non-expanded `if` expressions. It parses the condition as an optionally negated `contains` call, then scans the then block for a matching `insert` on the same receiver and value. If found before a mutation of the same set, it emits a lint covering both spans.

## Dependencies
The lint uses high-level if parsing, expression peeling, `SpanlessEq`, expression visitors with `ControlFlow`, type diagnostic names, symbols, syntax contexts, and rustc HIR method-call data.

## Integration Points
It is a late expression lint tied to standard `HashSet` and `BTreeSet` diagnostic item names.

## Risks
Borrowed values that are expensive or impossible to clone can make `contains` before `insert` intentional. The lint does not emit a rewrite, only a warning, because changing to `insert` may require ownership changes.

## Test/Build Signals
Tests should cover `HashSet`, `BTreeSet`, negated conditions, borrowed/dereferenced values, matching and nonmatching receivers/values, mutation before insert, macro spans, and nested expressions. Build risks include diagnostic symbol and visitor APIs.
