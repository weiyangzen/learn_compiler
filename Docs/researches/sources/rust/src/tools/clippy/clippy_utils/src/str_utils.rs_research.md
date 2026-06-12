# Research: sources/rust/src/tools/clippy/clippy_utils/src/str_utils.rs

## Purpose
This file contains Unicode-aware string utility helpers for casing, camel-case component detection, and common prefix/suffix matching. It tracks both character and byte positions so callers can safely slice UTF-8 strings.

## Important APIs/Data Structures
- `StrIndex { char_index, byte_index }` represents a position in both character and byte units.
- `camel_case_until`, `camel_case_start`, `camel_case_start_from_idx`, `camel_case_indices`, and `camel_case_split` detect and split CamelCase components.
- `StrCount { char_count, byte_count }` represents matched length in both units.
- `count_match_start` and `count_match_end` compute common prefix/suffix lengths.
- `to_snake_case` and `to_camel_case` perform simple identifier case conversion.

## Control Flow
Camel-case detection uses character iterators with byte offsets. `camel_case_until` scans forward from an uppercase start and stops when it reaches an invalid transition or a later component boundary. `camel_case_start_from_idx` scans backward from the end, respecting a starting byte index, to locate a component start. `camel_case_indices` repeatedly advances through component starts and `camel_case_split` turns those byte offsets into slices.

Prefix and suffix matching zip character streams from the start or end, then report both the number of matched chars and the corresponding byte length. Case conversion is intentionally simple: uppercase characters insert underscores for snake case, while camel case conversion uppercases after underscores and returns the original string if it already contains uppercase input.

## Dependencies
The file only depends on the Rust standard library's string, iterator, and Unicode case methods. It has no rustc or Clippy-internal dependencies.

## Integration Points
These helpers support lints that inspect identifier naming, compare renamed symbols, or build suggestions involving case conversion. The dual byte/character indexes are intended for safe slicing of source identifiers containing non-ASCII characters.

## Risks
The casing algorithms are heuristic and may not match every Unicode casing convention. `to_snake_case` splits every uppercase character, so acronyms become `a_b_c_d` rather than `abcd` or `abc_d`. `to_camel_case` refuses to transform any input containing uppercase characters. `camel_case_split` assumes `camel_case_indices` returns at least one offset, which it does for current logic, including empty strings.

## Test/Build Signals
This file has a local test module covering camel-case starts, partial matches, non-ASCII byte offsets, all-caps behavior, and splitting. Additional useful tests would cover `count_match_start`, `count_match_end`, and the case-conversion helpers.
