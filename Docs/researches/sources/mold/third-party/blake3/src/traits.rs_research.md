# Research: sources/mold/third-party/blake3/src/traits.rs

Source group: `group-007389-6d9fefee0180`
Grouped report: `Docs/researches/groups/group-007389-6d9fefee0180_research.md`

## `sources/mold/third-party/blake3/src/traits.rs`
- Purpose: optional integration layer implementing RustCrypto `digest`/`Mac` traits for `Hasher` and `OutputReader`.
- Important symbols/configuration: re-exports `digest`; implements `HashMarker`, `Update`, `Reset`, `OutputSizeUser`, `FixedOutput`, `FixedOutputReset`, `ExtendableOutput`, `ExtendableOutputReset`, `XofReader`, `KeySizeUser`, `BlockSizeUser`, `MacMarker`, and `KeyInit`.
- Dependencies: gated by `traits-preview`; relies on inherent `Hasher`/`OutputReader` methods and `digest::generic_array` types `U32` and `U64`.
- Integration role: adapts the crate to generic hashing/MAC ecosystems without changing core hashing logic.
- Risks: the feature is explicitly marked semver-unstable in `lib.rs` because upstream `digest` traits are preview-level. The trait `update`/`reset` impls intentionally call inherent methods with the same names; that is correct but easy to misread during maintenance.
- Study notes: tests verify parity between inherent and trait-driven flows, including reset variants and HMAC compatibility via `hmac::SimpleHmac<Hasher>`. The HMAC test is especially useful because BLAKE3 keyed hashing is not identical to HMAC, so the adapter must still satisfy generic HMAC expectations when wrapped externally.
