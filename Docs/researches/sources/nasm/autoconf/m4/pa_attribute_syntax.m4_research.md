# Research: sources/nasm/autoconf/m4/pa_attribute_syntax.m4

## Purpose
Provides a reusable source fragment for testing compiler attribute syntax.

## Important APIs/data structures
Defines `PA_ATTRIBUTE_SYNTAX`, which expands to `#include "autoconf/attribute.h"`.

## Control flow
No runtime flow; the macro injects a header include into Autoconf test sources.

## Dependencies
Depends on `autoconf/attribute.h`.

## Integration points
Used by function-attribute probing macros to make `ATTRIBUTE(...)` available in test programs.

## Risks
The include path must make `autoconf/attribute.h` visible during configure tests.

## Test/build signals
Attribute checks in configure should compile or fail based on real compiler support, not missing include errors.
