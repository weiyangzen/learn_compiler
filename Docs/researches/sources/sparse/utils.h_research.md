# Research: sources/sparse/utils.h

## Purpose
Declares miscellaneous allocation-backed utility APIs used by Sparse support code.

## Important APIs/Data Structures
Declares `hexval()`, `xmemdup()`, `xstrdup()`, `xasprintf()`, and `xvasprintf()` with documentation comments describing allocation behavior.

## Control Flow
Consumers include the header and call the helpers; implementation is in `utils.c`.

## Dependencies
Includes `<stddef.h>` and `<stdarg.h>`; documented allocation semantics depend on `__alloc_bytes()` from the allocation layer.

## Integration Points
This is the public include boundary for utility calls in tokenizer, parser, and diagnostics support.

## Risks
Documentation typos are minor, but callers must understand that returned memory belongs to Sparse's allocation scheme rather than standard `malloc` ownership.

## Test/Build Signals
Compile-time consumers and utility implementation linkage provide build signals.
