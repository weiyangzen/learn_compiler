# Research: sources/uclibc-ng/libuargp/Makefile.in

## Purpose

`libuargp/Makefile.in` selects and builds the standalone argp compatibility sources.

## Important APIs/Data Structures

Important variables include `CFLAGS-libuargp`, `libuargp_DIR`, `libuargp_OUT`, `libuargp_SRC-$(UCLIBC_HAS_ARGP)`, `CFLAGS-argp-xinl.c`, `libuargp_OBJ`, `libuargp-a-y`, `libuargp-so-y`, and the combined-object rule for `libuargp.oS`.

## Control Flow

When `UCLIBC_HAS_ARGP` is enabled, the make logic selects `argp-ba`, `argp-eexst`, `argp-fmtstream`, `argp-fs-xinl`, and other argp implementation files, applies GNU89 inline flags to `argp-xinl.c`, and emits PIC/archive object lists.

## Dependencies

It depends on uClibc build variables, `DOPIC`, the common compile macros, and the argp source set in this directory.

## Integration Points

This file is the build integration point for glibc-compatible argp parsing/help support as a separate uClibc-ng library.

## Risks

Configuration gating can omit all argp sources. Inline mode flags are important for headers that provide extern-inline bodies.

## Test/Build Signals

Signals include correct source lists under `UCLIBC_HAS_ARGP=y`, successful `libuargp.oS` combined build, and clean object removal.
