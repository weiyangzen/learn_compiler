# Research: sources/rust-clippy/clippy_lints/src/methods/verbose_file_reads.rs

## Purpose
Detects verbose `File::open(...).read_to_string/read_to_end` patterns that can use `std::fs::read_to_string` or `std::fs::read`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`, receiving call expression, receiver, file path argument, and method identity details.

## Control Flow
The check identifies a file-open receiver and a subsequent full-read method. It emits a diagnostic suggesting the corresponding `fs` convenience function and labels the verbose call.

## Dependencies
Uses path/type recognition for file APIs, source snippets, diagnostic builders, and method-call spans.

## Integration Points
Emits `VERBOSE_FILE_READS` for full-file read method chains.

## Risks
The convenience functions open and read in one call; suggestions must preserve error handling and target buffer semantics where possible.

## Test/Build Signals
Tests should cover `read_to_string`, `read_to_end`, path expressions, existing buffers, custom file-like types, and applicability of the replacement.
