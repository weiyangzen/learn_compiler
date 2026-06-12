# Research: sources/rust/src/tools/llvm-bitcode-linker/src/linker.rs

## Purpose
`linker.rs` implements a `Session` that links LLVM bitcode inputs, optimizes/internalizes them, and compiles optimized bitcode into a native output using LLVM command-line tools.

## Important APIs/data structures
`Session` stores optional CPU/features, exported symbols, input files, and derived output paths: linked bitcode `.o`, optimized `.optimized.o`, symbols `.txt`, and final output. Public methods are `new`, `add_file`, `add_exported_symbols`, and `lto`; private phases are `link`, `optimize`, and `compile`.

## Control flow
`lto` runs `link`, `optimize`, then `compile`. `link` invokes `llvm-link --ignore-non-bitcode`. `optimize` writes the exported symbol file, runs `opt` with `default<O*>`, `internalize`, and `globaldce`, optionally stripping debug info. `compile` invokes `llc`, adding `--mcpu` and `--mattr` when requested.

## Dependencies
It depends on `anyhow::Context`, `std::process::Command`, filesystem writes, `PathBuf`, `tracing`, and local `Optimization`.

## Integration points
The binary constructs and drives `Session`. The session assumes `llvm-link`, `opt`, and `llc` are installed and target-capable. Exported symbol lists govern internalization.

## Risks
External tool names are hard-coded and must be in `PATH`. Error logging unwraps stdout/stderr as UTF-8. The linked and optimized intermediate paths are derived by extension replacement and may collide with existing files.

## Test/build signals
No direct tests are present. Functional validation requires running the full LTO pipeline with known bitcode inputs and checking final output plus logs.
