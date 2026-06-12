# Research: sources/rustup/src/utils/units.rs

## Purpose

This file provides a small human-readable byte-size formatter used by rustup output. It converts raw byte counts into fixed-width bytes, KiB, MiB, or GiB strings.

## Important APIs/Data Structures

- `Size(usize)` is a copyable wrapper around a byte count.
- `Size::new` constructs a formatter value.
- `Display for Size` chooses units at 1024-based thresholds and formats larger units with one decimal place.

## Control Flow

Formatting converts the stored size to `f64`, compares it with GiB, MiB, and KiB thresholds in descending order, and writes either `{:5.1} GiB`, `{:5.1} MiB`, `{:5.1} KiB`, or `{size:3.0} B`.

## Dependencies

The module depends only on `std::fmt`.

## Integration Points

Callers can use `Size::new(bytes)` anywhere rustup needs compact user-facing file, download, or archive sizes. Because it is under `utils`, it is available across distribution, download, and CLI output code.

## Risks

The formatter uses binary units but fixed-width output, so snapshot tests are sensitive to spacing. Conversion to `f64` is acceptable for display but not exact for very large `usize` values. The current `suffix` variable is always empty, suggesting a possible placeholder for future formatting changes.

## Test/Build Signals

The local `unit_formatter_test` asserts formatting for 1 byte, 1 KiB, 1 MiB, and 1 GiB. Any spacing, unit, or precision change will show up immediately in that test and in snapshots that include size output.
