# Research: sources/rust-clippy/clippy_lints/src/methods/seek_from_current.rs

## Purpose
Detects `seek(SeekFrom::Current(0))` and suggests `stream_position()`.

## Important APIs/Data Structures
The entry point is `pub(super) fn check`. Helper `arg_is_seek_from_current` recognizes a `SeekFrom::Current` enum constructor with an unsuffixed zero literal.

## Control Flow
The check verifies that the receiver implements `std::io::Seek`, then validates the argument shape. If both match, it replaces the entire `seek` call with `<recv>.stream_position()`.

## Dependencies
Uses diagnostic items for `IoSeek`, trait implementation checks, enum variant constructor detection, integer literal matching, and snippets.

## Integration Points
Emits `SEEK_FROM_CURRENT`. The parent method pass supplies the `seek` call, receiver, and argument.

## Risks
Only exact `Current(0)` literals are linted. Equivalent constants or suffixed literals are not handled to avoid uncertain rewrites.

## Test/Build Signals
Tests should include `SeekFrom::Current(0)`, nonzero offsets, suffixed zero, non-`Seek` receivers, and snippet applicability.
