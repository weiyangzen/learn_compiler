# Research: sources/uclibc-ng/libutil/Makefile

## Purpose
Top-level make entry for building uClibc's `libutil` sublibrary.

## Important APIs/Data Structures
- Sets parent source/build directory variables.
- Includes `Rules.mak`, local `Makefile.in`, and global `Makerules`.
- Default target is `all: libs`.

## Control Flow
Make loads global configuration, local libutil object declarations, then common library rules.

## Dependencies
Depends on parent build infrastructure and `libutil/Makefile.in`.

## Integration Points
Supports `make -C libutil` while keeping the same variable conventions as the full uClibc build.

## Risks
Assumes relative paths are correct for subdirectory invocation. All actual source filtering is delegated, so this file is intentionally minimal.

## Test/Build Signals
Subdirectory build should produce the same libutil archive/shared objects selected by the global build.
