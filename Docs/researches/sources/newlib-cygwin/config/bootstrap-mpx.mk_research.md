# Research: sources/newlib-cygwin/config/bootstrap-mpx.mk

## Purpose
`bootstrap-mpx.mk` enables Intel MPX pointer-bounds checking for stage2 and stage3 bootstrap builds.

## Important APIs/data structures
It appends `-fcheck-pointer-bounds -mmpx -frandom-seed=1` to `STAGE2_CFLAGS` and `STAGE3_CFLAGS`, and adds MPX compile/link/runtime search options to `POSTSTAGE1_LDFLAGS`.

## Control flow
Inclusion applies MPX flags before post-stage1 compilers are built and linked. Link flags point to `libmpx`, `mpxrt`, and `mpxwrap` directories in the previous target build tree.

## Dependencies
It depends on compiler and target support for MPX, static `libmpx` and wrapper libraries, and the expected target library build layout.

## Integration points
The fragment integrates with `Makefile.tpl` stage CFLAGS and post-stage1 linker flags.

## Risks
MPX support is target-specific and may be unavailable or obsolete in many toolchains. Missing `libmpx` directories or unsupported `-mmpx` options fail the bootstrap.

## Test/build signals
Stage2/stage3 commands should include MPX flags, and post-stage1 links should find static MPX libraries. Unsupported-option diagnostics are clear failure signals.
