# Research: sources/newlib-cygwin/config/bootstrap-ubsan.mk

## Purpose
`bootstrap-ubsan.mk` enables UndefinedBehaviorSanitizer for stage2 and stage3 bootstrap builds.

## Important APIs/data structures
It appends `-fsanitize=undefined` to `STAGE2_CFLAGS` and `STAGE3_CFLAGS`, and appends `-fsanitize=undefined -static-libubsan` plus `libsanitizer/ubsan` `-B` paths to `POSTSTAGE1_LDFLAGS`.

## Control flow
The fragment augments later-stage compiler and linker flags so post-stage1 tools are built with UBSan instrumentation and linked against the in-tree sanitizer runtime.

## Dependencies
It depends on compiler support for UBSan, static `libubsan`, and the expected `libsanitizer` target build directories.

## Integration points
It integrates with `Makefile.tpl` stage variables and post-stage1 host exports.

## Risks
Unsupported sanitizer runtimes, missing `libsanitizer` directories, or target limitations can break links. UBSan instrumentation may also expose runtime failures in bootstrap tools.

## Test/build signals
Stage2/stage3 commands should show `-fsanitize=undefined`, links should include `-static-libubsan`, and sanitizer diagnostics during bootstrap indicate detected undefined behavior.
