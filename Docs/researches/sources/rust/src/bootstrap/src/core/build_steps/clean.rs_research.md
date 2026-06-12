# Research: sources/rust/src/bootstrap/src/core/build_steps/clean.rs

## Purpose
This file implements `./x.py clean` and targeted Cargo clean steps for rustc and std crate trees. It removes stale build artifacts while preserving selected caches by default.

## Important APIs/Data Structures
`CleanAll` is the default clean step. The `clean_crate_tree!` macro generates `Rustc` and `Std` clean steps for crate subsets. Important functions include `clean`, `clean_specific_stage`, `clean_default`, `rm_rf`, and `do_op`.

## Control Flow
`CleanAll::run` extracts `all` and `stage` from the `Clean` subcommand, rejects using both together, and calls `clean`. `clean` respects dry-run, removes `tmp`, then either removes the full output directory for `--all`, removes entries containing a stage prefix for `--stage`, or performs default cleanup. Default cleanup removes tmp/dist/warning state/shim dumps/rustfmt stamp and host artifacts except LLVM.

## Dependencies
It depends on `Builder`, `Build`, `Compiler`, `Mode`, `Kind`, `Subcommand`, build stamps, filesystem APIs, and helper `t`. Cargo clean steps use `builder.bare_cargo` and set `RUSTC_BOOTSTRAP=1` for std manifest parsing.

## Integration Points
The file backs `x clean`, `x clean --all`, `x clean --stage`, and crate-specific clean commands for compiler/std crates. It integrates with build output layout, host symlink layout, and Cargo package clean behavior.

## Risks
Recursive deletion is inherently risky, so path selection must stay precise. Windows read-only files, symlinked directories, non-empty directories, and running `bootstrap.exe` require special handling. Stage-prefix matching can remove any entry containing `stage{N+1}`.

## Test/Build Signals
Signals include successful clean commands in dry-run and real modes, preservation of download cache and LLVM in default mode, removal of stage-specific artifacts, and Windows cleanup behavior for read-only files or running bootstrap binaries.
