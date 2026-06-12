# Research: sources/rust/src/tools/rustfmt/src/config/file_lines.rs

## Purpose

`file_lines.rs` implements rustfmt's `--file-lines` support: a structured way to format only selected inclusive line ranges in selected files or stdin.

## Important APIs and Data Structures

- `LineRange` binds a `rustc_span::SourceFile` to inclusive `lo` and `hi` line numbers.
- `FileName` represents either a real path or stdin and converts from `rustc_span::FileName`.
- `Range` stores inclusive line bounds and provides `contains`, `intersects`, `adjacent_to`, and `merge`.
- `FileLines` stores either all lines (`None`) or a normalized map from `FileName` to sorted non-overlapping ranges.
- `JsonSpan` is the JSON interchange shape used by `--file-lines`.
- `FileLinesError` reports JSON parsing and canonicalization failures.

## Control Flow

JSON spans are parsed into `JsonSpan` values, canonicalized to stable file keys, grouped by file, then normalized. Normalization sorts each file's ranges and merges adjacent or intersecting spans so later membership checks can be simple range scans. `FileLines::all` represents unrestricted formatting, while `contains`, `intersects`, `contains_line`, and `contains_range` return true immediately for that mode.

Serialization support is split by context: `FileName` and `JsonSpan` serialize normally for CLI JSON, while `FileLines` itself intentionally panics or marks unreachable for TOML serialization/deserialization because project config files are not allowed to specify it.

## Dependencies

The module uses `rustc_span::SourceFile`, `serde`, `serde_json`, `thiserror`, `itertools`, `HashMap`, `PathBuf`, and `Arc`. It is re-exported through `config/mod.rs` and is one of the special `ConfigType` implementations in `config_type.rs`.

## Integration Points

The generated `Config` stores `file_lines` as a hidden control option. Formatting code uses it to decide whether a `LineRange` should be formatted or skipped. CLI code parses the JSON form and applies it via config overrides; tests use `FromStr` to exercise the same path.

## Risks

Canonicalization means paths must exist and must match the compiler's source-file paths; mismatches can silently make range filters fail to match. Inclusive line bounds and adjacent-range merging are easy off-by-one areas. The TOML panic is intentional, but reaching it would indicate a bug in config serialization filtering. `FileName::from` assumes rustfmt sees only local real paths or custom stdin names.

## Test/Build Signals

Unit tests cover range intersection, adjacency, containment, merge behavior, and JSON span output. Integration signals include correct partial formatting with `--file-lines`, stdin handling, no TOML serialization attempts, and stable behavior when ranges overlap or are adjacent.
