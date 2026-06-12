# Research: sources/rust/src/tools/rust-installer/src/compression.rs

## Purpose

Defines compression profiles, formats, parsing, encoding, decoding, and a multi-output encoder for installer tarballs.

## Important APIs and Data Structures

Important types are `CompressionProfile` (`NoOp`, `Fast`, `Balanced`, `Best`), `CompressionFormat` (`Gz`, `Xz`), `CompressionFormats`, trait `Encoder`, and `CombinedEncoder`. Parsing is implemented with `FromStr`/`TryFrom<&str>` and display formatting mirrors CLI strings.

## Control Flow

Encoding appends the format extension to a `.tar` path, removes any existing output, creates a new file, and returns a gzip or xz encoder configured from the profile. Decoding opens the matching compressed input. `CombinedEncoder` writes, flushes, and finishes all selected encoders in parallel using Rayon.

## Dependencies

Depends on `flate2`, `xz2`, `rayon`, `anyhow`, standard I/O, and `util` file helpers. XZ encoding uses a multithreaded stream builder with six threads.

## Integration Points

Used by `tarballer.rs` for output archive creation and by `combiner.rs` to detect and extract input tarballs. CLI fields in generator/combiner/tarballer expose the profile and formats.

## Risks

Risks include extension-only format detection, panics if `NoOp` reaches `encode`, CPU/thread assumptions for xz, and parallel writer errors that may leave partially written sibling archives.

## Test and Build Signals

Signals are compression-format tests in `test.sh`, direct CLI parse failures for unknown formats, and verifying that selected formats create exactly the expected archive files.
