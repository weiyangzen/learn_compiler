# Research: sources/rust/src/tools/llvm-bitcode-linker/src/target.rs

## Purpose
`target.rs` defines the set of targets supported by `llvm-bitcode-linker`.

## Important APIs/data structures
`Target` currently has one variant, `Nvptx64NvidiaCuda`, and derives `clap::ValueEnum`. `UnsupportedTarget` is the parse error type.

## Control flow
`FromStr` maps the string `nvptx64-nvidia-cuda` to the sole target variant and rejects all others. `Display` renders the same target triple.

## Dependencies
It depends on `clap::ValueEnum`, `thiserror`, and standard formatting/parsing traits.

## Integration points
The CLI requires `--target Target`, and `Session::new` logs the selected target. The current session does not otherwise use target to configure LLVM commands.

## Risks
Only one target is supported, and adding targets requires both enum changes and likely linker/llc command-line behavior changes. Since the target is logged but not applied, mismatches may go undetected.

## Test/build signals
No direct tests are present. CLI parsing of the supported triple and rejection of unsupported triples are the minimal signals.
