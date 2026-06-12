# Research: sources/rust/compiler/rustc_abi/src/extern_abi.rs

## Purpose
`extern_abi.rs` defines the ABI names accepted in `extern "{abi}"` contexts and supplies parsing, formatting, ordering, hashing, packing, and feature-gated ABI capability queries.

## Important APIs/Data Structures
The main enum is `ExternAbi`, covering C/system/Rust-family ABIs, custom/unadjusted/Swift, Arm, GPU, interrupt, x86, and x86_64 conventions. The `abi_impls!` macro generates `ALL_VARIANTS`, `as_str`, `as_packed`, `from_packed`, and `FromStr`.

## Control Flow
String parsing is a direct match over known ABI spellings. Equality, ordering, and hashing are based on `as_str`, with a hash prefix breaker. Under `nightly`, `supports_c_variadic` classifies ABIs that may import C variadic functions, and `supports_guaranteed_tail_call` rejects conventions that cannot be direct calls or cannot guarantee tail calls.

## Dependencies
The file depends on standard comparison, formatting, hashing, and `AbiFromStrErr`. Nightly builds add stable hashing, encoding/decoding, diagnostic argument conversion, `StableOrd`, and `rustc_span::Symbol` for unstable-feature reporting.

## Integration Points
This is the frontend ABI spelling table used by parsing and diagnostics. It also feeds `CanonAbi` display and downstream ABI validation. The `FALLBACK` constant defines the default `extern fn` ABI as non-unwinding C.

## Risks
`ALL_VARIANTS` order is semantically tested to be lexicographic, so adding a variant in the wrong position breaks tests. Packed indices are derived from the array order, so changing order can affect serialized or compact representations. Capability methods must stay synchronized with codegen and language rules for variadics and tail calls.

## Test/Build Signals
The companion tests check lookup for known and unknown ABI names and enforce lexicographic ordering of `ALL_VARIANTS`. Additional signals come from compile tests that exercise variadic and tail-call ABI restrictions.
