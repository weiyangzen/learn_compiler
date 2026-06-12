# Research: sources/llvm-project/polly/lib/External/isl/isl_hash_private.h

## Purpose

`isl_hash_private.h` exposes the internal `isl_hash_table_first()` helper to isl implementation files while including the public hash table declarations.

## Important APIs and Data Structures

- Includes `<isl/hash.h>` for `struct isl_hash_table` and `struct isl_hash_table_entry`.
- Declares `struct isl_hash_table_entry *isl_hash_table_first(struct isl_hash_table *table);`.

## Control Flow

There is no runtime control flow in this header. It is an include guard plus one private function declaration.

## Dependencies

The header depends on the public isl hash header for table and entry type definitions.

## Integration Points

Internal isl modules include this header when they need to scan for the first occupied hash entry without exposing that helper as part of the public API.

## Risks

The header is intentionally minimal. The main risk is API drift if `isl_hash_table_first()` changes signature in `isl_hash.c` without updating this private declaration.

## Test and Build Signals

Build signals are successful compilation of files that include this header and link against `isl_hash_table_first()`. No standalone runtime tests are needed beyond hash-table tests that exercise first-entry lookup.
