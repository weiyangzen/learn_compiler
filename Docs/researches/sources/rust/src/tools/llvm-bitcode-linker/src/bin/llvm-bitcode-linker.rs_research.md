# Research: sources/rust/src/tools/llvm-bitcode-linker/src/bin/llvm-bitcode-linker.rs

## Purpose
This binary provides the CLI for `llvm-bitcode-linker`, collecting input files and target/options before running the linker session.

## Important APIs/data structures
`Args` derives `clap::Parser` and includes input files, exported symbols, input directories, target triple, target CPU/features, output path, LTO flag, debug flag, and optimization level.

## Control flow
`main` initializes a debug-level tracing subscriber, parses CLI arguments, constructs `Session::new`, adds exported symbols and files, then calls `linker.lto(args.optimization, args.debug)`.

## Dependencies
It depends on `clap`, `tracing-subscriber`, `PathBuf`, and library exports `Optimization`, `Session`, and `Target`.

## Integration points
The binary is the public command-line surface for the library session in `linker.rs`. It currently parses `-L` input directories and `--lto` but does not pass those values into `Session`.

## Risks
Unused CLI fields can mislead users. The `--lto` flag is parsed but LTO is always executed by calling `lto`. External LLVM tool failures surface from the library.

## Test/build signals
No direct tests are present. CLI smoke testing should cover argument parsing for target and optimization values plus successful external tool invocation.
