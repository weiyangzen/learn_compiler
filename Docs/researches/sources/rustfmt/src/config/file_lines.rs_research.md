# Research: sources/rustfmt/src/config/file_lines.rs

## Purpose
`file_lines.rs` supports formatting only selected line ranges. It models input filenames, inclusive line ranges, per-file range maps, JSON CLI serialization, and range membership checks.

## Important APIs/data structures
`FileName` distinguishes real paths from stdin and converts from `rustc_span::FileName`. `LineRange` ties a rustc `SourceFile` to inclusive `lo` and `hi` line numbers. `Range` is an inclusive line interval with `contains`, `intersects`, adjacency, and merge logic.

`FileLines` wraps either `None` for all files/all lines or a `HashMap<FileName, Vec<Range>>` for selected ranges. Public methods include `all`, `is_all`, `from_ranges`, `files`, `to_json_spans`, `intersects`, `contains_line`, and `contains_range`. `JsonSpan` is the JSON representation accepted by `--file-lines`.

## Control flow
`from_ranges` normalizes each file's ranges by sorting and merging intersecting or adjacent intervals. Membership checks canonicalize the queried real path before looking it up, with stdin passing through unchanged. `FromStr` parses a JSON array of spans, canonicalizes filenames, groups ranges per file, then normalizes.

Serialization of `FileName` maps stdin to `"stdin"` and real paths to UTF-8 strings. `FileLines` itself deliberately panics on TOML deserialization and is unreachable on serialization because it is meant for CLI-only configuration.

## Dependencies
The file uses `rustc_span::SourceFile`, serde, serde_json, `thiserror`, `itertools`, `HashMap`, `PathBuf`, and `Arc`.

## Integration points
`Config` exposes `file_lines` as a hidden, non-user-facing option, and `config_type.rs` gives `FileLines` a config type hint. Formatting code can query `FileLines` to decide whether a span or line should be formatted. CLI code can pass JSON through `Config::override_value` because `FileLines` implements `FromStr`.

## Risks
Canonicalization requires paths to exist; invalid or not-yet-created files cause `CannotCanonicalize` during JSON parsing and can make lookups fail. Ranges are inclusive, so off-by-one mistakes are easy at call sites. `Range::adjacent_to` uses `hi + 1`, which assumes non-overflowing line numbers. HashMap iteration makes display and JSON span order nondeterministic unless callers sort.

## Test/build signals
Inline tests cover range intersection, adjacency, containment, merging, and JSON span output. Additional confidence comes from CLI tests that exercise `--file-lines` against real source files.
