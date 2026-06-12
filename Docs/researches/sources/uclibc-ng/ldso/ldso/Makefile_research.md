# Research: sources/uclibc-ng/ldso/ldso/Makefile

## Purpose
Standalone make entry for building the `ldso/ldso` dynamic-loader component.

## Important APIs/Data Structures
Defines `top_srcdir`, `top_builddir`, `and all: libs`, `then includes common make rules and the local Makefile.in`.

## Control Flow
Make evaluation establishes root paths two levels up, imports `Rules.mak`, maps the default target to `libs`, imports component-specific build rules, and then includes `Makerules`.

## Dependencies
Depends on `../../Rules.mak`, `Makefile.in`, `and ../../Makerules`.

## Integration Points
Allows the loader component to be invoked directly while still using the same build machinery as the full uClibc tree.

## Risks
The relative paths are tightly coupled to directory depth. Real build behavior is delegated to `Makefile.in`, so this file gives little local validation.

## Test/Build Signals
`make -C sources/uclibc-ng/ldso/ldso` should parse the common rules and reach the loader shared-object build targets.
