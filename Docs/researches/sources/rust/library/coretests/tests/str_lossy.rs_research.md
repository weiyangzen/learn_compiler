# Research: sources/rust/library/coretests/tests/str_lossy.rs

## Purpose
This file tests lossy UTF-8 chunk iteration and debug formatting for byte strings containing valid and invalid UTF-8.

## Important APIs/Data Structures
The tests use `utf8_chunks()`, each chunk's `valid()` and `invalid()` accessors, and `utf8_chunks().debug()`. Macro `assert_chunks!` expresses expected sequences of valid string slices and invalid byte slices.

## Control Flow
`chunks` iterates over chunk sequences for valid ASCII, valid multilingual UTF-8, isolated invalid bytes, incomplete multibyte prefixes, overlong encodings, out-of-range sequences, and surrogate ranges. `debug` formats lossy debug output and compares exact escaped strings.

## Dependencies
It depends on byte-string literals, UTF-8 validation logic, replacement/debug escaping behavior, and the test harness.

## Integration Points
The chunk iterator under test supports lossy string conversion and debug display paths that need to preserve valid runs while identifying invalid byte spans.

## Risks
Expected chunk boundaries are exact. Changes to UTF-8 validation, invalid-sequence grouping, or debug escaping will break tests even if higher-level lossy output remains similar.

## Test/Build Signals
Passing tests confirm valid and invalid segments are split as expected and debug formatting escapes invalid bytes consistently.
