# Research: sources/rust/library/test/src/term/terminfo/parser/compiled.rs

## Purpose
Parses ncurses-compatible compiled terminfo database entries.

## Important APIs/data structures
Static name tables map bool, number, and string capability indexes to short or long names. Public parser API is `parse(file, longnames) -> Result<TermInfo, String>`. `msys_terminfo` creates a small built-in fallback entry.

## Control flow
`parse` reads the magic number, detects extended format, validates section lengths, reads terminal names, bools, numbers, string offsets, and the string table, then builds `TermInfo` maps. It handles padding and absent capabilities encoded as `0xFFFF`; `0xFFFE` yields an empty capability.

## Dependencies
Depends on `std::io`, `HashMap`, and `TermInfo`.

## Integration points
Called by `TermInfo::from_path`; `msys_terminfo` is used for MSYS mintty fallback.

## Risks
Bounds checking depends on offsets and section lengths. The parser only supports filesystem entries, not hashed terminfo databases.

## Test/build signals
`compiled/tests.rs` validates table length consistency; runtime parsing depends on real system terminfo files.
