# Research: sources/rust/library/std/src/sys/path/windows_prefix.rs

## Purpose

This file parses Windows-style path prefixes for both Windows and Cygwin. It recognizes disk, UNC, verbatim, verbatim UNC, verbatim disk, and device namespace prefixes.

## Important APIs/Data Structures

Important structures are `PrefixParser` and `PrefixParserSlice`. Public functions are `parse_prefix` and `parse_next_component`; private helpers are `parse_drive` and `parse_drive_exact`.

## Control Flow

`parse_prefix` normalizes the first bytes for separator matching, handles leading `\\`, checks for verbatim `\\?\`, device `\\.\`, UNC server/share pairs, or disk prefixes like `C:`. `parse_next_component` slices an `OsStr` at the next recognized separator, using stricter backslash-only rules for verbatim paths.

## Dependencies

The file depends on platform separator helpers from the parent module, byte-level `OsStr` access, and `crate::path::Prefix`.

## Integration Points

Windows and Cygwin path modules re-export `parse_prefix`. Generic `Path` component parsing and absolute classification use the returned `Prefix` variants.

## Risks

Parsing must slice WTF-8 only at ASCII separator boundaries. Cygwin's POSIX path exception and verbatim `/` allowance differ from Windows. `parse_drive_exact` avoids over-recognizing drive prefixes inside verbatim forms.

## Test/Build Signals

Tests should cover all prefix variants, drive-letter case normalization, incomplete UNC paths, slash/backslash mixtures, verbatim separator differences, Cygwin POSIX paths, and component splitting boundaries.
