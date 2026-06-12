# Research: sources/rust/compiler/rustc_codegen_gcc/build_system/src/clean.rs

## Purpose
This file implements the build-system `clean` command.

## Important APIs/Data Structures
`CleanArg` represents `all`, `ui-tests`, and `--help`. Public API is `run() -> Result<(), String>`. Helpers are `clean_all`, `clean_ui_tests`, and `usage`.

## Control Flow
`CleanArg::new` reads the third process argument after binary and command. `clean_all` removes target, sysroot, build sysroot target, cloned project build directories, and selected files. `clean_ui_tests` runs `find ... -name stamp -delete` across rust test directories.

## Dependencies
It depends on filesystem deletion, `get_sysroot_dir`, `remove_file`, `run_command`, and the repository's build directory layout.

## Integration Points
CI workflows call `./y.sh clean all` between build/test stages. UI test cleanup supports rustc test reruns by deleting stamp files.

## Risks
Cleanup is intentionally broad and ignores many deletion errors. Hard-coded rust build target paths assume `x86_64-unknown-linux-gnu`. Running from the wrong directory could remove unintended relative paths.

## Test/Build Signals
After `clean all`, subsequent builds should recreate target/sysroot state from scratch. After `clean ui-tests`, rustc UI tests should rerun rather than using stamps.
