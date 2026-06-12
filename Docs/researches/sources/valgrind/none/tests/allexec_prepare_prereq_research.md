# Research: sources/valgrind/none/tests/allexec_prepare_prereq

## Purpose
Prepares architecture-specific `allexec32` and `allexec64` links before the `allexec` regression test runs.

## Important APIs/Data Structures
The main shell function is `pair arch32 arch64`. It uses `../../tests/arch_test` to decide which architecture builds are present, then creates hard links or symlinks with `ln -f` and `ln -f -s`.

## Control Flow
For each architecture pair, `pair` first checks whether either side is available. If the 32-bit side exists it hard-links its `allexec`; otherwise it symlinks `allexec32` to `allexec64`. It applies the mirror logic for the 64-bit link. The script covers x86/amd64, ppc32/ppc64, s390x, arm/arm64, mips32/mips64, nanomips, and riscv64 before exiting zero.

## Dependencies
Depends on `/bin/sh`, `ln`, the relative `arch_test` helper, compiled per-architecture `allexec` binaries, and a writable test directory.

## Integration Points
Used as a prerequisite by the Nulgrind allexec tests so the C test can always execute `./allexec32` and `./allexec64` independent of single-arch or bi-arch configuration.

## Risks
Relative paths assume a specific working directory. Symlink fallback can mask missing architecture coverage by pointing both names at one executable. A typo in synthetic unavailable arch names would alter fallback behavior.

## Test/Build Signals
After execution, `allexec32` and `allexec64` should exist. Failures surface later as `exec failed` output from the C test or as missing-file diagnostics.
