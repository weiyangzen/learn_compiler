# Research: sources/uclibc-ng/libuargp/Makefile

## Purpose

`libuargp/Makefile` is the directory-level entry point for building the standalone uClibc-ng argp library.

## Important APIs/Data Structures

It sets top-level source/build paths, includes `Rules.mak`, declares `all: libs`, includes `Makefile.in`, and includes common `Makerules`.

## Control Flow

The file delegates source selection and object rules to `Makefile.in` while anchoring relative paths for this directory.

## Dependencies

It depends on top-level uClibc make infrastructure and adjacent `Makefile.in`.

## Integration Points

It integrates libuargp into the normal `libs` build target.

## Risks

Wrong directory depth or include order would break standalone builds or common rule resolution.

## Test/Build Signals

Signals are successful libuargp object/library creation when `UCLIBC_HAS_ARGP` is enabled.
