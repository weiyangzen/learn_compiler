# Research: sources/uclibc-ng/extra/scripts/MAKEALL

## Purpose
`MAKEALL` is a shell helper for quick cross-architecture build testing of uClibc. It discovers or accepts cross-compilers, creates per-architecture defconfigs, adjusts `.config`, builds, and summarizes pass/fail/skip sets.

## Important APIs/Data Structures
Shell functions include `setconfig for editing .config`, `get_arches for alias expansion`, `find_compiler for target-triplet probing`, `do_make for quiet make invocation`, `and mark_arch for accumulating result lists. Environment inputs include MAKE`, `BUILD_NCPUS`, `CROSS_COMPILE`, `CROSS_COMPILER_PREFIX`, `and KERNEL_HEADERS`.

## Control Flow
If no architectures are supplied, the script extracts `TARGET_* entries from extra/Configs/Config.in. For each architecture it finds a compiler`, `runs distclean`, `defconfig`, `oldconfig`, `sets compiler and kernel header paths`, `runs the build`, `writes <arch>.log`, and records the result.

## Dependencies
It depends on POSIX shell utilities, `awk`, `grep`, `sed`, `tee`, `make targets`, `a uClibc source tree root`, `and cross compiler commands named like <triplet>-gcc`.

## Integration Points
The script drives top-level uClibc makefiles and generated `.config` values. It is a smoke test for architecture configuration coverage.

## Risks
`sed -i` modifies `.config` in place. Compiler discovery is heuristic and may pick an unintended toolchain. Logs and temporary `.fail` files are written in the current directory.

## Test/Build Signals
The final summary prints skipped architectures and either `All arches passed!` with exit 0 or pass/fail lists with exit 1.
