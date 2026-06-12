# Research: sources/rust/src/tools/clippy/clippy_lints/src/redundant_static_lifetimes.rs

## Purpose
Implements `REDUNDANT_STATIC_LIFETIMES`, suggesting removal of explicit `'static` lifetimes in const and static reference types where elision is allowed.

## Important APIs/Data Structures
`RedundantStaticLifetimes` stores `MsrvStack`. `visit_type` recursively traverses arrays, slices, tuples, and references, producing suggestions for references with explicit `StaticLifetime`.

## Control Flow
`check_item` gates on MSRV and skips expansions. It visits free const and static item types, but does not check associated consts because elision is not valid there.

## Dependencies
Uses rustc AST item/type nodes, `clippy_utils` snippets/diagnostics, MSRV extraction, and `kw::StaticLifetime`.

## Integration Points
Runs as an early pass over AST items. It integrates with MSRV attribute extraction and Rust lifetime elision rules for const/static items.

## Risks
Associated consts, macros, and complex nested type spans are the primary hazards. Suggestions rely on reconstructing `&mut` and inner type snippets accurately.

## Test/Build Signals
Tests should cover consts, statics, associated const exclusion, nested tuples/arrays/slices, mutable refs, non-`'static` lifetimes, MSRV gates, and macro-generated items.
