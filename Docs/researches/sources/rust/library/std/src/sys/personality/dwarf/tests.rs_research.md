# Research: sources/rust/library/std/src/sys/personality/dwarf/tests.rs

## Purpose

This file tests `DwarfReader` primitive and LEB128 decoding behavior.

## Important APIs/Data Structures

The single test `dwarf_reader` uses `DwarfReader::new`, `read::<u8>`, `read::<u16>`, `read::<u32>`, `read_uleb128`, `read_sleb128`, and `read::<i8>`.

## Control Flow

The test reads a fixed byte slice in sequence, checking that fixed-width unaligned reads advance correctly and that known ULEB128 and SLEB128 encodings decode to `624485` and `-624485`.

## Dependencies

The file depends on the parent `DwarfReader` module and Rust's integer byte-order helpers used in assertions.

## Integration Points

It is included by `dwarf/mod.rs` under `#[cfg(test)]` and guards the reader used by LSDA parsing in `dwarf/eh.rs`.

## Risks

The test covers reader mechanics but not invalid encodings, overflow, or full EH action parsing. Endianness expectations are embedded through `to_be` assertions.

## Test/Build Signals

Passing this unit test confirms basic stream advancement and LEB128 decoding. Broader unwind integration tests are still needed for `EHAction` behavior.
