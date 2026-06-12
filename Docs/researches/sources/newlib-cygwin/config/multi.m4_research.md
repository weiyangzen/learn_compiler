# Research: sources/newlib-cygwin/config/multi.m4

## Purpose

`multi.m4` adds GCC-style multilib configuration support. It exposes `--enable-multilib`, computes the path back to the multilib support script, and arranges for `config-ml.in` to update generated Makefiles.

## Important APIs and Data Structures

- `AM_ENABLE_MULTILIB([MAKEFILE], [REL-TO-TOP-SRCDIR])` is the only macro.
- It substitutes `multi_basedir`.
- Inputs include `with_target_subdir`, `with_multisrctop`, `with_multisubdir`, `multilib_arg`, `CONFIG_FILES`, `CC`, `CXX`, `GFORTRAN`, and `GCJ`.

## Control Flow

The macro parses `--enable-multilib`, defaulting to `yes`, and computes `multi_basedir` from `srcdir`, the target subdirectory, and the caller's relative path. If the default build is native but a multilib subdirectory is configured, it sets `cross_compiling=maybe`. During output, it sources `${multi_basedir}/config-ml.in` only when the relevant Makefile is being generated.

## Dependencies

It depends on Autoconf output hooks, GCC's `config-ml.in`, shell variables provided by the top-level configure, and compiler variables passed into the output command environment.

## Integration Points

Target libraries call this macro so their generated Makefiles gain multilib recursion, flags, and subdirectory handling. It links per-library configure output to the top-level GCC multilib machinery.

## Risks

Path calculation is sensitive to in-source versus out-of-source builds and target-subdirectory layouts. Incorrect `multi_basedir` prevents sourcing `config-ml.in`, silently dropping multilib support. The macro mutates `cross_compiling` to `maybe`, which can affect later configure tests.

## Test and Build Signals

Configure should accept `--enable-multilib` and `--disable-multilib`, substitute the expected `multi_basedir`, and generate Makefiles with multilib rules only when enabled. A multilib build should recurse into the expected variant directories.
