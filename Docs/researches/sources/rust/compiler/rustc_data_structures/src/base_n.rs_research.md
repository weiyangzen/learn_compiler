# Research: sources/rust/compiler/rustc_data_structures/src/base_n.rs

## Purpose

`base_n.rs` converts unsigned integers to compact ASCII base-N strings, with bases up to 64 and constants for case-insensitive/alphanumeric subsets.

## Important APIs/Data Structures

- Constants: `MAX_BASE = 64`, `ALPHANUMERIC_ONLY = 62`, `CASE_INSENSITIVE = 36`.
- `BASE_64` is the digit alphabet `0-9`, `a-z`, `A-Z`, `@`, `$`.
- `BaseNString` stores a fixed 128-character buffer and start offset.
- `ToBaseN` provides `to_base`, `to_base_fixed_len`, and type-specific `encoded_len`.
- Implementations exist for `u128`, `u64`, and `u32`.

## Control Flow

`to_base` repeatedly takes `n % base`, writes the corresponding digit from the end of a fixed buffer, divides by the base, and stops at zero. `to_base_fixed_len` first computes the minimal representation, then shifts the visible start to the fixed width for the type/base. Deref, `AsRef<str>`, and `Display` expose the selected buffer suffix as a string.

## Dependencies

The module uses `std::ascii::Char` for an ASCII-only buffer and `fmt` for display. Its tests are declared from `base_n/tests.rs`.

## Integration Points

It is a utility for rustc data structures needing deterministic compact identifiers, hashes, or names without heap formatting beyond the stack-like fixed buffer.

## Risks

The code assumes callers provide a base within the defined alphabet; there is no explicit bounds check beyond indexing panic. `to_base_fixed_len` relies on correct `encoded_len` for each integer type.

## Test/Build Signals

Signals are the included unit tests round-tripping values through `from_str_radix` for bases 2 through 36 and boundary values for `u32`, `u64`, and `u128`.
