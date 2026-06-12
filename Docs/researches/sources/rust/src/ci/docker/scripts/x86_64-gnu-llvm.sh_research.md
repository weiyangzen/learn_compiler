# Research: sources/rust/src/ci/docker/scripts/x86_64-gnu-llvm.sh

## Purpose
This script defines extra checks for the x86_64 GNU LLVM CI job, emphasizing 32-bit target coverage and alternate bootstrap frontends.

## Important APIs/Data Structures
It uses `../x`, `../x.ps1`, and `RUSTFLAGS_NOT_BOOTSTRAP="-Znext-solver=globally"` for a stage 1 library build.

## Control Flow
The script runs stage-2 `mir-opt` tests for `i686-unknown-linux-gnu`, runs UI tests in `--pass=check` mode through `x.ps1`, then rebuilds the standard library with the next trait solver enabled.

## Dependencies
It depends on Bash, executable `x` and `x.ps1` frontends on Linux, an i686 target toolchain, and Rust bootstrap.

## Integration Points
`jobs.yml` uses this for PR `x86_64-gnu-llvm-21` checks with GCC codegen enabled.

## Risks
The script intentionally tests alternate entrypoints; failure can indicate wrapper breakage rather than compiler failure. i686 target support must be installed in the image.

## Test/Build Signals
Signals are passing MIR-opt output checks, UI check-pass mode, and successful std rebuild with the next solver.
