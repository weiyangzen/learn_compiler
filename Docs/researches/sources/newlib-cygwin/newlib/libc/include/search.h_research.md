# Research: sources/newlib-cygwin/newlib/libc/include/search.h

## Purpose
This header declares standard table, tree, and linear search APIs.

## Important APIs/data structures
It declares `ENTRY`, `ACTION`, and `VISIT` style search types when enabled, plus `hcreate`, `hdestroy`, `hsearch`, `insque`, `remque`, `lfind`, `lsearch`, `tdelete`, `tdestroy`, `tfind`, `tsearch`, and `twalk`.

## Control flow
The header uses feature visibility to expose POSIX/XSI/GNU functions. Callback-based APIs dispatch comparisons and tree traversal behavior at runtime.

## Dependencies
It relies on standard size types and C linkage support from included system headers.

## Integration points
Generic libc users include this for hash-table and tree utilities. Implementations must preserve callback signatures and node lifetime semantics.

## Risks
The APIs are pointer-heavy and callback-driven; mismatched comparison functions or object sizes cause runtime memory errors. `hsearch` uses global table state, which can be a thread-safety concern.

## Test/build signals
Tests should create hash tables, perform successful and failed searches, exercise queue insertion/removal, and traverse binary trees with all `VISIT` cases.
