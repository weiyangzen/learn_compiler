# Research: sources/rust/src/tools/clippy/clippy_lints/src/useless_vec.rs

## Purpose
This file implements `USELESS_VEC`, a performance lint that suggests arrays or slices where `vec!` allocation is unnecessary.

## Important APIs/Data Structures
- `UselessVec` stores stack-size threshold, MSRV, test allowance, and a `span_to_state` buffer.
- `VecState` records whether a `vec!` callsite can be changed or must not be changed.
- `VecToArray` represents whether local usage permits array/slice conversion.
- `SuggestedType` formats replacements as array, shared slice, or mutable slice.

## Control Flow
`check_expr` recognizes `vec!` or borrowed `vec!` expressions and skips configured test contexts. `expr_usage_requires_vec` checks parent usage: local bindings are scanned for only slice-like uses, for-loops are allowed with sufficient MSRV, and adjusted slice types are accepted. Candidate replacements are bounded by copy requirements for repeated elements, constant lengths, and `too_large_for_stack`. Diagnostics are delayed until `check_crate_post`, where callsites seen in a true `Vec`-requiring context are suppressed.

## Dependencies
The lint uses Clippy config, vector macro parsing, constant evaluation, type layout, copy checks, local-use visitors, test detection, comment detection, MSRV checks, HIR parent inspection, and rustc layout APIs.

## Integration Points
The delayed `span_to_state` map integrates with macro expansion behavior where one source `vec!` invocation can expand into both array-compatible and Vec-required contexts. It also integrates with Clippy's stack-size policy.

## Risks
The analysis must avoid suggesting stack arrays that are too large or non-copy repeated elements that would change semantics. Macro callsite sharing is a major false-positive risk and is handled by buffering states until crate end.

## Test/Build Signals
Tests should cover borrowed vecs, local slice-only uses, method/index uses, for loops under MSRV, repeated elements, non-copy repeats, large arrays, macro argument reuse, comments in vec macros, and test config. Build signals include vector macro helper or type layout API changes.
