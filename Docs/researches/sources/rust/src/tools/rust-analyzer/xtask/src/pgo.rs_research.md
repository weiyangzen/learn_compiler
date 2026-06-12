# Research: sources/rust/src/tools/rust-analyzer/xtask/src/pgo.rs

## Purpose
This file provides profile-guided optimization helpers for rust-analyzer builds.

## Important APIs/Data Structures
Public helpers are `gather_pgo_profile`, `build_command`, and `apply_pgo_to_cmd`. `PgoTrainingCrate` from flags selects either rust-analyzer itself or a GitHub repository as the training workload.

## Control Flow
`gather_pgo_profile` creates a fresh `rust-analyzer-pgo` directory, locates `llvm-profdata`, builds rust-analyzer with `-Cprofile-generate`, optionally clones a training crate, runs `analysis-stats -q --run-all-ide-things`, gathers `.profraw` files, and merges them into `merged.profdata`. `apply_pgo_to_cmd` adds `-Cprofile-use=<profile>` to another command.

## Dependencies
It depends on `xshell`, `anyhow`, filesystem/path APIs, `rustc --print=target-libdir`, `llvm-profdata`, `git`, and the rust-analyzer binary produced by cargo.

## Integration Points
`install.rs` and `dist.rs` call these helpers to build optimized server artifacts.

## Risks
PGO relies on llvm-tools availability and a successful instrumented run. The training repository syntax is `owner/repo@revision`, implemented via `git clone --branch`, so tags/branches work better than arbitrary revisions. Empty profile output is treated as a hard error.

## Test/Build Signals
Validation is a successful PGO-enabled install or dist build. The key artifact is `rust-analyzer-pgo/merged.profdata`, followed by a successful optimized rebuild.
