# Research: sources/rust/library/proc_macro/src/bridge/fxhash.rs

## Purpose
Embeds a small copy of rustc's fast non-cryptographic Fx hash implementation for proc_macro interners without adding an external dependency.

## Important APIs/Data Structures
Defines `FxHashMap<K, V>` as a `HashMap` using `BuildHasherDefault<FxHasher>`, struct `FxHasher { hash: usize }`, architecture-sized constant `K`, and `Hasher` implementations for byte slices and integer write methods.

## Control Flow
`write` consumes input in `usize`, `u32`, `u16`, and `u8` chunks depending on pointer width and remaining length. Each chunk rotates, xors, and multiplies the current hash. Integer-specific writes feed values directly through `add_to_hash`.

## Dependencies
Depends on `std::collections::HashMap`, `BuildHasherDefault`, `Hasher`, pointer-width cfgs, and native-endian byte conversion.

## Integration Points
Used by `symbol.rs` for the client-side string-to-symbol interner map.

## Risks
FxHash is intentionally not DOS-resistant; it is appropriate for compiler-internal use but not adversarial maps. Behavior differs by pointer width, so persisted hash values must never be relied on.

## Test/Build Signals
No direct tests. Symbol interning performance and correctness during proc_macro expansion are the practical signals.
