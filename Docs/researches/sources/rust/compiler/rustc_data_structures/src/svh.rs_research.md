# Research: sources/rust/compiler/rustc_data_structures/src/svh.rs

## Purpose
`Svh` represents a Strict Version Hash for crates, used by incremental compilation and crate version mismatch detection.

## Important APIs/Data Structures
`Svh` wraps a `Fingerprint` and derives copy, equality, debug, encode/decode, hash, and stable hash traits. APIs include `new`, `as_u128`, `to_hex`, and `Display`.

## Control Flow
The type is a value wrapper. `to_hex` formats the underlying fingerprint as a zero-padded 32-character lowercase hexadecimal string, and `Display` pads that string into the formatter.

## Dependencies
The module depends on `crate::fingerprint::Fingerprint`, formatting, and rustc macro derives.

## Integration Points
The comment points to SVH calculation in `rustc_incremental`; this type carries the resulting hash through crate metadata and comparisons.

## Risks
This module does not compute the hash; correctness depends on upstream SVH calculation and fingerprint stability. Display format changes could affect diagnostics or metadata tooling.

## Test/Build Signals
No local tests are present; derive and formatting correctness are validated through compiler metadata/incremental tests.
