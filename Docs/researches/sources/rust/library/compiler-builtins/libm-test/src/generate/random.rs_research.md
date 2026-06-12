# Research: sources/rust/library/compiler-builtins/libm-test/src/generate/random.rs

## Purpose

Provides deterministic random input generation for fuzz-like libm tests. It samples full float bit patterns, including NaNs and infinities, and bounded integer ranges so randomized tests can be reproduced from a seed.

## Important APIs/Data Structures

`SEED_ENV` is `LIBM_SEED`; `SEED` is a `LazyLock<[u8; 32]>` read from the environment or generated randomly. `RandomInput` supplies `get_cases`. `random_floats` maps random integer bit patterns into floats. `random_ints` samples integer ranges. Macro implementations cover unary, binary, ternary float tuples, mixed integer/float signatures, and integer tuple signatures. `get_test_cases` returns a `KnownSize` iterator and count.

## Control Flow

On first use, the seed is resolved and validated as exactly 32 bytes, then `ChaCha8Rng` is initialized from that seed for each per-argument stream. Counts come from `iteration_count(ctx, argnum)`. Integer ranges come from `int_range` or full type range. Multi-argument generators produce Cartesian products from independently seeded streams, then multiply counts for the expected total.

## Dependencies

The file depends on `rand`, `rand_chacha`, `libm::support::{Float, Int}`, `run_cfg` iteration/range helpers, `num::full_range`, and `generate::{KnownSize, product2, product3}`. It uses `CheckCtx` to select counts and operation-specific integer constraints.

## Integration Points

The random generator is used by Musl and MPFR comparison tests. The seed is included in `run_cfg::iteration_count` log messages for random contexts, making failures reproducible. The tuple implementations are selected by `Op::RustArgs` through generic test harnesses rather than by function name.

## Risks

Every argument stream starts from the same seed, so correlated pairs may occur in Cartesian products; this is reproducible but not statistically independent. A malformed `LIBM_SEED` panics at startup. Full-bit float generation intentionally produces NaNs with many payloads, so validation must correctly handle basis-specific NaN behavior.

## Test/Build Signals

Build signals are missing `RandomInput` implementations for new `RustArgs` shapes and type bounds for `StandardUniform`/`SampleUniform`. Runtime signals include seed logging, count assertions from `KnownSize`, and deterministic reproduction by rerunning with the logged `LIBM_SEED`.
