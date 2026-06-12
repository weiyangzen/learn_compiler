# Research: sources/rust/compiler/rustc_symbol_mangling/src/hashed.rs

## Purpose
This file implements the `Hashed` symbol mangling variant. It emits a compact symbol containing the relevant crate name plus a stable hash of the full mangled name.

## Important APIs/Data Structures
- `mangle` accepts `TyCtxt`, `Instance`, optional instantiating crate, and a closure that computes the full mangled name.
- `push_hash64` encodes a `Hash64` with v0 base-62 integer encoding and prefixes it with a length plus `H`.
- The emitted prefix starts as `"_RNxC"` followed by a v0 identifier for the chosen crate name.

## Control Flow
The mangler chooses `instantiating_crate` when present, otherwise the instance's defining crate. It writes the crate name using `v0::push_ident`, hashes the full mangling string inside rustc's stable hashing context, and appends the base-62-encoded 64-bit hash without the final v0 integer terminator.

## Dependencies
This file depends on stable hashing traits, `Hash64`, `CrateNum`, `Instance`, `TyCtxt`, and helper functions from `v0`.

## Integration Points
`lib.rs` selects this path when the responsible crate's `SymbolManglingVersion` is `Hashed`. It uses v0 as the canonical full-name source while avoiding the length and verbosity of full v0 output in the final linker symbol.

## Risks
- Hash collisions are possible in principle because the final discriminator is 64-bit.
- The crate-name choice is important for generic functions emitted in downstream crates; using the defining crate would delay some conflicts until runtime.
- The function depends on `full_mangling_name` being deterministic under stable hashing.

## Test/Build Signals
Relevant signals are symbol-mangling tests with `-C symbol-mangling-version=hashed`, demangling validation in `compute_symbol_name`, and link tests involving downstream generic instantiations.
