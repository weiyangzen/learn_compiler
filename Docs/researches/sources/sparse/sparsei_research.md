# Research: sources/sparse/sparsei

## Purpose
`sparsei` is a shell runner for executing `sparse-llvm` output with LLVM's interpreter/JIT tool `lli`.

## Important APIs/Data Structures
Script state consists of `SPARSEOPTS`, `JIT_OPT`, `DIRNAME`, and `LLI`. `--jit` clears interpreter forcing, while `--no-jit` adds `-force-interpreter`.

## Control Flow
The script rejects an empty argument list. It parses `--jit` and `--no-jit`, forwards all other arguments to `sparse-llvm`, and pipes the generated bitcode to `lli`.

## Dependencies
It depends on POSIX `sh`, `llvm-config`, `lli`, and the adjacent `sparse-llvm` binary.

## Integration Points
This is the execution wrapper for the LLVM backend, useful for quick smoke tests without writing objects or invoking the system linker.

## Risks
The script uses `set +e`, so failures in `sparse-llvm` or `lli` may not be surfaced robustly in all calling contexts. LLVM versions differ in support for `-force-interpreter`, so `--no-jit` can be version-sensitive.

## Test/Build Signals
Useful signals include running a simple C program through `sparsei`, checking exit status propagation, and validating both `--jit` and `--no-jit` where the installed `lli` supports them.
