# Research: sources/rust/src/tools/rust-analyzer/lib/smol_str/tests/test.rs

## Purpose
Validates `SmolStr` behavior across representation size, conversion traits, property-based roundtrips, builder transitions, Unicode handling, string extensions, and optional serialization features.

## Important APIs/data structures
Tests exercise `SmolStr`, `SmolStrBuilder`, `ToSmolStr`, `format_smolstr!`, `StrExt`, `Arc<str>` conversions, serde derives, and Borsh traits. Property tests use `proptest` for arbitrary strings and whitespace patterns.

## Control flow
Unit tests cover fixed examples and representation expectations. Property tests generate strings and compare `SmolStr` length, emptiness, allocation state, and contents to standard strings. Feature-gated modules run serde and borsh roundtrip or invalid-data cases.

## Dependencies
Uses `std::sync::Arc`, `proptest` when not under Miri, `serde`/`serde_json` behind the `serde` feature, and `borsh` behind `borsh` plus `std`.

## Integration points
This is the main consumer-level safety net for `src/lib.rs`, `src/serde.rs`, and `src/borsh.rs`. It encodes expectations about `SmolStr` size on 64-bit targets and inline capacity behavior.

## Risks
Some tests intentionally create invalid UTF-8 with unsafe code to verify Borsh errors; those must stay isolated. Allocation expectations are tied to the 23-byte inline cap and will need updates if representation changes.

## Test/build signals
Run default `cargo test`; run feature coverage with `cargo test --features serde,borsh`. Property tests are skipped under Miri.
