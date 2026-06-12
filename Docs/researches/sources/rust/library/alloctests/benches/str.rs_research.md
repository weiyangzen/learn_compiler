# Research: sources/rust/library/alloctests/benches/str.rs

## Purpose
Measures `str` traversal, splitting, joining, substring search, and generated pattern matching. It focuses on UTF-8 heavy paths where ASCII fast paths, reverse iteration, predicate splitting, and `contains` algorithms can regress independently.

## Important APIs/Data Structures
`#[bench]` functions use `Bencher` and `black_box`. The benchmark surface includes `chars`, `char_indices`, reverse iterators, `split` with char, extern function, closure, and slice patterns, `join`, `contains`, and macro-generated `match_indices`/pattern tests through `make_test_inner!` and `make_test!`.

## Control Flow
Each direct benchmark creates a representative string literal or generated string, then repeatedly consumes an iterator or search result inside `b.iter`. Search benchmarks vary haystack and needle size to cover short, long, repeated, equal, and hostile cases. Macros generate repeated benchmark bodies for multiple pattern types without changing the measurement structure.

## Dependencies
Depends on the unstable `test` crate and on standard `str` pattern APIs. It does not import project-local helpers; all measured behavior comes from Rust's core/std string slice implementation exposed through the prelude.

## Integration Points
The file is part of `alloctests` benches and complements string and slice tests by tracking performance rather than semantic correctness. It is especially tied to `Pattern` internals and substring search optimizations in the standard library.

## Risks
Tiny string benchmarks can be dominated by loop overhead if `black_box` placement changes. Unicode literals must stay valid and representative. Pattern API changes can invalidate macro-generated cases or alter which implementation path is being measured.

## Test/Build Signals
Libtest benchmark timings are the expected signal. Nightly `test` support is required. Build failures usually indicate `Pattern` or benchmark harness API changes; runtime regressions appear as slower iterator, split, or search timings.
