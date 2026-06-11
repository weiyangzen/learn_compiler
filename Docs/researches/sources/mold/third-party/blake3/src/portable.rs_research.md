# Research: sources/mold/third-party/blake3/src/portable.rs

Source group: `group-007389-6d9fefee0180`
Grouped report: `Docs/researches/groups/group-007389-6d9fefee0180_research.md`

## `sources/mold/third-party/blake3/src/portable.rs`
- Purpose: pure-Rust baseline implementation of the BLAKE3 compression and “hash many” routines, used directly on unsupported targets and as the oracle for SIMD tests.
- Important symbols: `g` and `round` implement the BLAKE mixing function; `compress_pre` builds and runs the 16-word state across seven rounds; `compress_in_place` and `compress_xof` derive chaining-value and XOF outputs; `hash1` and `hash_many` handle whole-block chunk/parent hashing.
- Dependencies: relies on constants and helpers from `crate` and endianness helpers from `platform`.
- Integration role: functional reference within the optimized implementation, and the fallback used by `Platform::Portable`.
- Risks: although simpler than SIMD backends, it still encodes the exact flag, counter, and word-layout semantics. Any mismatch here would corrupt both fallback behavior and cross-backend test baselines.
- Study notes: `compress_xof` differs from `compress_in_place` by XORing both halves of the final state, matching BLAKE3 root-output semantics. The module tests only compare the portable logic against itself plus shared helpers; stronger cross-checks live in `test.rs`.
