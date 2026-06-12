# Research: sources/rust/compiler/rustc_codegen_llvm/src/coverageinfo/mapgen/spans.rs

## Purpose

`coverageinfo/mapgen/spans.rs` converts Rust `Span` values into the line and byte-column coordinates required by LLVM coverage mapping. It validates those coordinates before they are embedded so malformed spans do not cause `llvm-cov` to fail while generating reports.

## Important APIs and Data Structures

- `Coords` stores 1-based start/end line numbers and byte columns.
- `Coords::make_coverage_span` attaches a `LocalFileId` and produces an FFI `CoverageSpan`.
- `make_coords(source_map, file, span)` is the public conversion function.
- `check_coords` validates nonzero coordinates, `end_col` high-bit constraints, and ordering.

## Control Flow

`make_coords` rejects empty spans early. It converts the span's low and high byte positions into file-relative positions, looks up the line index in the supplied `SourceFile`, computes byte columns relative to the line start, and adds one to make both line and column values 1-based. It then applies doctest line offsets to start and end lines, builds `Coords`, and delegates validation to `check_coords`.

`check_coords` verifies three conditions: no coordinate is zero, the high bit of `end_col` is unset, and `(start_line, start_col) <= (end_line, end_col)`. If all pass, the coordinates are returned. Otherwise it logs enough detail for debugging, triggers a debug assertion, and returns `None` so the caller can skip that coverage region.

## Dependencies

The file depends on `rustc_span::source_map::SourceMap`, `SourceFile`, `Span`, byte-position helpers, local coverage FFI types, and `LocalFileId` from `mapgen.rs`.

## Integration Points

`covfun.rs` calls `make_coords` for every code or branch mapping span and then converts successful results into `CoverageSpan`s. Invalid spans are skipped before they reach `llvm_cov::write_function_mappings_to_buffer`.

## Risks

Column numbers must be byte columns, not character columns; using normal source-map display columns would break LLVM's expectations. The high bit of `end_col` is reserved by coverage mapping for gap regions, so ordinary regions must reject it. Doctest line offsets are applied, but the comment notes there is no corresponding doctest column offset support. Skipping invalid spans avoids user-facing `llvm-cov` crashes but may reduce reported coverage fidelity.

## Test/Build Signals

Signals include coverage tests for normal spans, multi-line spans, doctests, macro-heavy code, non-ASCII source text where byte columns differ from character columns, empty or malformed spans, and forced span-discard options. End-to-end `llvm-cov` should not fail with improperly ordered regions.
