# Research: sources/rust/library/std/src/sys/personality/dwarf/eh.rs

## Purpose

This file parses GCC-style DWARF Language-Specific Data Area records and maps an instruction pointer to the exception-handling action required by Rust unwinding.

## Important APIs/Data Structures

Important constants are the `DW_EH_PE_*` pointer encoding values. Important types are `EHContext`, `EHAction`, and landing-pad pointer aliases. Key functions are `find_eh_action`, `interpret_cs_action`, `round_up`, `read_encoded_offset`, and `read_encoded_pointer`.

## Control Flow

`find_eh_action` reads LSDA headers, determines landing-pad base and call-site table location, then searches call-site entries for the current IP. It returns cleanup, catch, filter, none, or terminate actions. On SjLj ARM Darwin, it interprets the IP as a call-site index instead of an address range.

## Dependencies

The file depends on `DwarfReader`, pointer provenance helpers, target cfg for SjLj exceptions, and unwind metadata conventions from GCC/Itanium DWARF EH.

## Integration Points

`sys/personality/gcc.rs` calls this parser from its personality routine. The returned `EHAction` decides whether the unwinder continues, reports a handler, or installs a landing pad context.

## Risks

Incorrect pointer encoding interpretation can break unwinding or jump to invalid landing pads. The code must handle PC-relative, data-relative, function-relative, aligned, indirect, and omitted encodings exactly. SjLj behavior is target-specialized.

## Test/Build Signals

Build signals are personality compilation across supported unwind targets. Tests should cover ULEB/SLEB reading, LSDA with cleanup/catch/filter/no-action, pointer encodings, terminate paths, and SjLj-specific table interpretation where possible.
