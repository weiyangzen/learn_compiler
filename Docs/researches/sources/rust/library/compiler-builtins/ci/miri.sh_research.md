# Research: sources/rust/library/compiler-builtins/ci/miri.sh

## Purpose
This script runs Miri validation for memory intrinsic tests on representative targets.

## Important APIs/Data Structures
It exports `MIRIFLAGS="-Zmiri-tree-borrows"` and defines targets `x86_64-unknown-linux-gnu`, `armv7-unknown-linux-gnueabihf`, and `s390x-unknown-linux-gnu`.

## Control Flow
For each target, it invokes `cargo miri test --manifest-path builtins-test/Cargo.toml --no-default-features --target <target> -- mem`, restricting execution to tests whose names match `mem`.

## Dependencies
It depends on Bash, Cargo Miri, installed target support, and the `builtins-test` package.

## Integration Points
The script specifically validates `builtins-test/tests/mem.rs`, covering one target with `mem_unaligned`, one without, and a big-endian target.

## Risks
Tree Borrows is required because some raw pointer patterns are incompatible with Stacked Borrows. Running broader tests under Miri would be too slow, so non-memory intrinsic UB is not covered here.

## Test/Build Signals
Any Miri undefined-behavior finding or test assertion failure stops the script. Passing all three targets is a strong signal for pointer bounds and endian-sensitive memory behavior.
