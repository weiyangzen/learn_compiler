# Research: sources/mold/third-party/blake3/b3sum/src/unit_tests.rs

Source group: `group-007383-0def464b9802`
Grouped report: `Docs/researches/groups/group-007383-0def464b9802_research.md`

## `sources/mold/third-party/blake3/b3sum/src/unit_tests.rs`
- Purpose and role: unit-tests parser/formatter edge cases for the `b3sum` checkfile path layer, specifically `crate::parse_check_line` and `crate::filepath_to_string`, which sit between CLI text I/O and filesystem paths.
- Important symbols and dependencies: destructures `crate::ParsedCheckLine { file_string, is_escaped, file_path, expected_hash }`; compares against `blake3::Hash`; uses `std::path::Path`; exercises tagged form (`BLAKE3 (...) = ...`), untagged form (`hash  path`), escaping, Windows slash rules, and invalid character rejection.
- Risks and study notes: behavior is intentionally OS-divergent under `cfg!(windows)` and `cfg!(not(windows))`; parser rejects uppercase hex, malformed escapes, NUL, and replacement char, so compatibility with external checksum files depends on these strict rules; this file is the clearest spec for accepted checkfile syntax.
