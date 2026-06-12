# Research: sources/rust/src/tools/clippy/clippy_lints/src/lifetimes.rs

## Purpose
This file implements the `Lifetimes` pass for `ELIDABLE_LIFETIME_NAMES`, `EXTRA_UNUSED_LIFETIMES`, and `NEEDLESS_LIFETIMES`. It finds explicit lifetimes that can be replaced with `'_`, removed via elision, or removed because they are unused.

## Important APIs/Data Structures
The pass stores MSRV in `Lifetimes`. Important helpers include `check_fn_inner`, `could_use_elision`, `has_where_lifetimes`, `RefVisitor`, `LifetimeChecker`, and `BodyLifetimeChecker`. Data structures record lifetime usages, usage context flags, generic parameter maps, and nested elision sites for function pointers and `Fn` trait references.

## Control Flow
The pass checks free functions, inherent/trait methods, trait methods with required or provided bodies, and impl lifetime parameters. `check_fn_inner` rejects external macro spans and where-clauses with lifetimes, validates type parameter bounds, computes lifetimes that could be elided, suppresses proc-macro diagnostics only when needed, and reports elidable or unused lifetimes. Elision analysis collects input/output reference lifetimes, handles explicit self type MSRV limitations, checks body patterns and lifetime captures, rejects higher-scope and higher-ranked ambiguity cases, and reports only lifetimes that occur in elidable positions.

## Dependencies
The file depends heavily on HIR intravisit traversal, rustc generics/lifetime kinds, trait references, body IDs, MSRV constants, proc-macro detection, method trait-ref lookup, and diagnostic suggestion APIs.

## Integration Points
`lib.rs` registers `Lifetimes::new(conf)` as a late pass. It interacts with MSRV configuration through explicit self type elision support and uses rustc elision semantics encoded in HIR visitor checks.

## Risks
Lifetime elision correctness is subtle around where-clauses, higher-ranked trait bounds, function pointer types, explicit self types before Rust 1.81, trait signatures, and proc-macro spans. The code deliberately returns early in ambiguous contexts to avoid false positives.

## Test/Build Signals
Tests should cover free functions, methods, trait items, impl generics, unused lifetimes, anonymous lifetime suggestions, where-clause suppression, HRTBs, function pointers, explicit self types with MSRV gates, async functions, and proc-macro spans. Build signals include successful use of HIR visitors and nested filters.
