# Research: sources/rust/library/std/src/sys/args/zkvm.rs

## Purpose
Provides zkVM command-line argument iteration from a static ABI-provided argument list.

## Important APIs/Data Structures
Defines `args()`, internal `get_args()`, static `ARGS: OnceLock<Vec<&'static OsStr>>`, custom `Args` over slice iterators, and iterator trait implementations that clone to `OsString`.

## Control Flow
`get_args` asks the zkVM ABI for argument count/metadata, allocates or reads argument bytes, converts them to platform `OsStr`, and caches the result in `OnceLock`. `args` returns an iterator over the cached static slice.

## Dependencies
Depends on zkVM ABI helpers, `OnceLock`, `OsStr`, `OsString`, platform os string buffers, and iterator traits.

## Integration Points
Selected by `args/mod.rs` for `target_os = "zkvm"`. It is paired with zkVM allocation and environment ABI calls.

## Risks
The static lifetime depends on ABI-provided or leaked backing storage. Exact behavior depends on zkVM word/byte layout and argument metadata correctness.

## Test/Build Signals
Build signal is zkVM cfg. Tests should cover zero args, forward/back iteration, exact size, and malformed ABI data if the platform can simulate it.
