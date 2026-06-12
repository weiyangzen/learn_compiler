# Research: sources/rust/library/stdarch/aarch64-miri-tests.txt

## Purpose
This file lists the subset of AArch64 tests selected for Miri execution in CI.

## Important APIs/Data Structures
- Test filters: `test_vld3`, `test_vld4`, `neon::load_tests`, and `neon::store_tests`.
- The file is plain newline-separated text consumed by shell command substitution.

## Control Flow
There is no executable flow in the file. The `miri` job in `main.yml` reads it with `cat`, joins lines with spaces via `tr`, and passes the resulting filters to `cargo miri test -p core_arch --target aarch64-unknown-linux-gnu`.

## Dependencies
It depends on test names existing in `core_arch` AArch64/NEON test modules. The CI job also uses `RUSTFLAGS="-Ctarget-cpu=neoverse-v3"` and the AArch64 target.

## Integration Points
This file is the configuration bridge between the workflow and selected Miri-compatible stdarch tests. It keeps slow or unsupported Miri coverage focused on pointer-heavy load/store intrinsics.

## Risks
Renaming tests without updating this file silently drops or breaks intended Miri coverage depending on how filters resolve. Adding unsupported intrinsic tests can make the Miri job fail because many platform intrinsics are not supported by Miri.

## Test/Build Signals
The `Run some tests with miri` workflow job validates the filters by executing `cargo miri test` with them. Passing Miri gives UB-oriented signal for the selected AArch64 load/store tests only, not the full architecture surface.
