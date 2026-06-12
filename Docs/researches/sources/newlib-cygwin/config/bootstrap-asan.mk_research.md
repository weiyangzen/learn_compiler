# Research: sources/newlib-cygwin/config/bootstrap-asan.mk

## Purpose
`bootstrap-asan.mk` enables AddressSanitizer during stage2 and stage3 bootstrap builds.

## Important APIs/data structures
It exports `LSAN_OPTIONS="detect_leaks=0"`, appends `-fsanitize=address` to `STAGE2_CFLAGS` and `STAGE3_CFLAGS`, and augments `POSTSTAGE1_LDFLAGS` with `-fsanitize=address`, `-static-libasan`, and build-tree `libsanitizer/asan` search paths.

## Control flow
Inclusion appends sanitizer compile and link flags before post-stage1 host tools are built. LeakSanitizer is suppressed globally for the bootstrap environment.

## Dependencies
It depends on compiler support for AddressSanitizer, static `libasan`, and the target build tree containing `libsanitizer` directories.

## Integration points
The fragment integrates with `Makefile.tpl` stage variables, `POSTSTAGE1_HOST_EXPORTS`, and runtime/library path setup for later compiler stages.

## Risks
Sanitizer runtimes may not be available for all hosts or targets. Static sanitizer linking and explicit `-B` paths are sensitive to build-tree layout.

## Test/build signals
Stage2 and stage3 command lines should show `-fsanitize=address`; link steps should find `libasan`. Runtime sanitizer reports during bootstrap indicate detected memory errors.
