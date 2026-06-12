# Research: sources/rust/src/tools/llvm-bitcode-linker/src/opt.rs

## Purpose
`opt.rs` defines supported LLVM optimization levels for the bitcode linker and converts them between CLI strings and LLVM pass-pipeline display names.

## Important APIs/data structures
`Optimization` is a `clap::ValueEnum` with variants `O0`, `O1`, `O2`, `O3`, `Os`, and `Oz`; default is `O0`. `InvalidOptimizationLevel` is the parse error type.

## Control flow
`FromStr` accepts both bare values (`0`, `1`, `s`, `z`) and prefixed forms (`O0`, `Os`). `Display` renders the LLVM pipeline spelling used in `default<...>`.

## Dependencies
It depends on `clap::ValueEnum`, `thiserror`, and standard formatting traits.

## Integration points
The CLI uses `Optimization` for `-O`, and `linker.rs` formats it into the `opt --passes=default<...>` pipeline.

## Risks
Any new optimization levels require updates to enum variants, clap names, parsing, and display. The display output must match LLVM pass-manager expectations.

## Test/build signals
No direct tests are present. CLI parsing and successful `opt` invocation are the practical signals.
