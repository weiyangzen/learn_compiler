# Research: sources/rust/library/core/src/unicode/printable.py

## Purpose

This Python script generates `library/core/src/unicode/printable.rs`, the compressed table and lookup implementation used to decide whether a Unicode scalar should be considered printable for Rust formatting/debug output.

## Important APIs and Data Structures

- `Codepoint` stores a numeric code point and Unicode general category.
- `get_codepoints` parses `UnicodeData.txt`, expands named `First`/`Last` ranges, and fills missing code points.
- `get_escaped` selects code points whose categories should be escaped, excluding the ordinary space character.
- `to_ranges` coalesces consecutive escaped code points, with cut points at `0x10000` and `0x20000`.
- `compress_singletons` groups singleton escaped values by high byte.
- `compress_normal` encodes alternating printable/non-printable run lengths using one or two bytes.
- `main` downloads or opens `UnicodeData.txt`, partitions ranges, compresses them, and prints Rust source.

## Control Flow

The script reads Unicode data, expands it into a stream of all code points up to `0x110000`, filters categories `Cc`, `Cf`, `Cs`, `Co`, `Cn`, `Zl`, `Zp`, and `Zs` except space, then coalesces those into ranges. Singletons and two-code-point ranges in planes 0 and 1 are stored as singleton tables; longer ranges are stored as run-length encoded normal tables. Higher code points become direct Rust range checks.

The output begins with a generated-file warning, emits the shared Rust `check` function and `is_printable`, then emits singleton and normal compressed constants.

## Dependencies

The script uses Python standard-library modules `collections`, `csv`, `os`, and `subprocess`. It fetches `UnicodeData.txt` with `curl` if the file is not present locally. The generated Rust depends on the table format this script prints.

## Integration Points

Its only intended product is `unicode/printable.rs`. Updating Unicode printability requires rerunning this generator with the desired Unicode data source and committing the regenerated Rust file together with any broader Unicode table updates.

## Risks

The script depends on UnicodeData range markers being well-formed; missing `Last` markers raise errors. Its compression format is custom and tightly coupled to the generated Rust `check` function. Network fetching with `curl` introduces reproducibility concerns unless the input file is pinned or already present. Category policy changes alter user-visible debug escaping.

## Test and Build Signals

A successful run should produce Rust that compiles without manual edits. Behavioral signals are formatting tests for printable and escaped characters, spot checks around ASCII, space separators, surrogates, private-use/unassigned ranges, and boundaries at `0x10000` and `0x20000`.
