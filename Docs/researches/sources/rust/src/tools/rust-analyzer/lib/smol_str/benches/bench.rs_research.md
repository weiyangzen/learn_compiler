# Research: sources/rust/src/tools/rust-analyzer/lib/smol_str/benches/bench.rs

## Purpose
Benchmarks core `SmolStr` construction, cloning, comparison, formatting, case conversion, and replacement behavior across inline and heap-sized strings.

## Important APIs/data structures
Uses Criterion benchmark functions for `format_smolstr!`, `SmolStr::from`, `SmolStr::clone`, equality, `StrExt::to_lowercase_smolstr`, `StrExt::to_ascii_lowercase_smolstr`, and `StrExt::replace_smolstr`. `TEST_LENS` covers 12-byte inline, 50-byte heap, and 1000-byte heap cases.

## Control flow
Each bench generates random alphanumeric input of the target length, runs the operation inside `b.iter`, and asserts equivalence with the standard library result outside the hot operation state.

## Dependencies
Depends on `criterion`, `rand`, standard `hint::black_box`, and public `smol_str` APIs.

## Integration points
The benchmark target is declared in the crate manifest. It validates performance-sensitive paths implemented in `src/lib.rs`, especially inline storage, heap allocation, and ASCII fast paths.

## Risks
Randomized input can make exact benchmark comparisons noisy between runs. The lowercase benchmark includes a non-ASCII terminal character to cover expansion behavior, but most inputs are still alphanumeric.

## Test/build signals
Run with `cargo bench --bench bench` from the crate. Assertions inside benchmarks provide correctness smoke checks while Criterion reports performance.
