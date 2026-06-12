# Research: sources/rust/src/tools/rust-analyzer/lib/line-index/Cargo.toml

## Purpose
This manifest defines the `line-index` crate, which maps flat `TextSize` offsets to and from line/column positions, including conversions for wide encodings used by editor protocols.

## Important APIs/Data Structures
- Package metadata sets `name = "line-index"`, version `0.1.2`, description, dual license, repository, and edition `2024`.
- Runtime dependencies are `text-size` and `nohash-hasher`.
- Dev dependency `oorandom` supports randomized/order-shuffled character coverage in tests.
- `[lints] workspace = true` opts into workspace lint configuration.

## Control Flow
Cargo resolves this crate and compiles `src/lib.rs` plus the test module `src/tests.rs`. The dependency set matches the implementation: `text-size` supplies offset/range types, and `nohash-hasher` provides integer-key maps for per-line wide-character data.

## Dependencies
The crate depends on `text-size` for compact text offsets/ranges, `nohash-hasher` for `IntMap`, workspace lint settings, and `oorandom` for test-only randomized character ordering.

## Integration Points
The crate provides offset conversion infrastructure needed by language-server and IDE code that must translate between Rust's UTF-8 offsets and LSP/editor UTF-16 or UTF-32 columns.

## Risks
- Dependency version changes can affect offset representation or map behavior.
- SIMD implementation details in `src/lib.rs` are target-specific, so the manifest's edition/rust-version context must remain compatible with those intrinsics.
- Test-only randomization should remain deterministic enough in assertions despite randomized ordering input.

## Test/Build Signals
Useful signals are `cargo check -p line-index` and `cargo test -p line-index`, especially the tests that compare newline detection, multibyte detection, and UTF-8/wide encoding round trips.
