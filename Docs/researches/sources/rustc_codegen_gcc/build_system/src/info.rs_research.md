# Research: sources/rustc_codegen_gcc/build_system/src/info.rs

## Purpose
The `info` command prints the libgccjit path that the build system would use, without downloading a missing prebuilt libgccjit artifact.

## Important APIs/Data Structures
`run()` constructs a default `ConfigInfo`, parses shared configuration arguments, sets `no_download = true`, calls `setup_gcc_path`, and prints `config.gcc_path` when available.

## Control Flow
Arguments after `info` are either `--help` or delegated to `ConfigInfo::parse_argument`. After parsing, `no_download` prevents `download_gccjit_if_needed` from fetching the shared object; the path is still computed from config or explicit flags. The command exits after printing the path.

## Dependencies
It depends entirely on `ConfigInfo` for parsing and path resolution. It reads `config.toml` or honors `--gcc-path` like the rest of the build system.

## Integration Points
`main.rs` dispatches the `info` subcommand here. Scripts can call it to discover libgccjit location without triggering downloads, which is useful in CI or diagnostic flows.

## Risks
With `download-gccjit = true`, the printed path may not contain a downloaded `libgccjit.so` because `no_download` suppresses fetching. Consumers must treat it as an intended location, not proof of an existing library.

## Test/Build Signals
Success prints a single path. Failures mirror config parsing and `libgccjit.version` lookup errors from `ConfigInfo`.
