# Research: sources/newlib-cygwin/config/bootstrap-lto.mk

## Purpose
`bootstrap-lto.mk` enables slim LTO for stage2 and stage3 bootstrap builds on hosts with linker plugin support.

## Important APIs/data structures
It appends `-flto=jobserver -frandom-seed=1` to `STAGE2_CFLAGS` and `STAGE3_CFLAGS`, disables LTO for profile generation with `STAGEprofile_CFLAGS += -fno-lto`, and defines `LTO_AR`, `LTO_RANLIB`, `LTO_EXPORTS`, and `LTO_FLAGS_TO_PASS`.

## Control flow
The fragment changes compile flags and redirects archive tools to previous-stage `gcc-ar` and `gcc-ranlib` so archives preserve plugin metadata during later stages.

## Dependencies
It depends on previous-stage GCC wrappers, linker plugin support, `gcc-ar`, `gcc-ranlib`, and stable build paths such as `$(HOST_SUBDIR)/prev-gcc`.

## Integration points
`Makefile.tpl` consumes `LTO_EXPORTS` in post-stage1 host exports and `LTO_FLAGS_TO_PASS` in recursive make arguments.

## Risks
If the host linker or archive tools lack plugin support, slim LTO archives may fail to link. The `prev-gcc` paths must be valid at the time recursive builds run.

## Test/build signals
Build logs should show `gcc-ar`, `gcc-ranlib`, and `-flto=jobserver`. Archive or link failures mentioning missing LTO plugin indicate integration problems.
