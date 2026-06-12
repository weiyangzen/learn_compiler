# Research: sources/newlib-cygwin/include/gdb/gdb-index.h

## Purpose
Publishes attribute bit definitions for the `.gdb_index` section so tools beyond GDB, such as readelf, can decode and construct symbol index entries.

## Important APIs/Data Structures
Defines bit positions and masks for a 32-bit CU-index/attribute word: 24 bits of CU index, 4 reserved bits, 3 symbol-kind bits, and 1 static/global bit. `gdb_index_symbol_kind` enumerates none, type, variable, function, other, and unused values. Macros get and set static, kind, reserved, and CU fields.

## Control Flow
No runtime flow exists here. Producers initialize a word, set CU/kind/static fields with macros, and consumers extract fields to interpret index entries.

## Dependencies
No external headers are included. It depends on the `.gdb_index` binary format contract.

## Integration Points
Used by GDB, index writers, readelf/objdump-like tools, and build tools that generate or validate `.gdb_index`.

## Risks
Setter macros OR bits into the existing value rather than clearing fields first, so callers should start from zero or clear fields manually. Reserved bits must stay zero when kind is none for compatibility.

## Test/Build Signals
Signals include `.gdb_index` read/write tests, compatibility tests with older index versions, symbol-kind decoding tests, and validation that reserved bits are preserved or rejected according to format rules.
