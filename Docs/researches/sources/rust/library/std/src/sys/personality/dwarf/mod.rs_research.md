# Research: sources/rust/library/std/src/sys/personality/dwarf/mod.rs

## Purpose

This file defines small utilities for reading DWARF-encoded byte streams. It is currently compiled broadly to avoid regressions even though only specific targets use it directly.

## Important APIs/Data Structures

The main type is `DwarfReader { ptr: *const u8 }`. Important methods are `new`, unsafe `read<T>`, unsafe `read_uleb128`, and unsafe `read_sleb128`. It also exposes the `eh` submodule.

## Control Flow

`read<T>` performs an unaligned read from the current pointer and advances by the type size. `read_uleb128` and `read_sleb128` repeatedly read bytes until the continuation bit clears, accumulating 7-bit payload chunks and sign-extending SLEB values.

## Dependencies

The file depends on raw pointer operations, `size_of`, and the DWARF variable-length integer encoding.

## Integration Points

`dwarf/eh.rs` uses `DwarfReader` to parse LSDA records for the GCC/libunwind personality implementation.

## Risks

All reads are unsafe and assume the underlying DWARF stream is valid and long enough. Overflow checks are minimal because the data comes from compiler-generated unwind metadata.

## Test/Build Signals

Unit tests in `dwarf/tests.rs` validate primitive reads and LEB128 decoding. Additional integration signals come from successful unwinding and panic/catch behavior on GCC-style EH targets.
