# Research: sources/rustfmt/tests/source/associated_type_bounds.rs

## Purpose
This rustfmt source fixture exercises formatting behavior for `associated_type_bounds.rs`. It contains intentionally styled or misstyled Rust syntax so the system test can compare rustfmt output against the matching target fixture.

## Important APIs/Data Structures
- Symbols declared: f, g, h, i, j.
- Module/use relationships: none explicit.
- Leading context: See #3657 - https://github.com/rust-lang/rustfmt/issues/3657; ![feature(associated_type_bounds)].

## Control Flow
The file is discovered by the system test harness, formatted with the applicable config annotations/defaults, and compared byte-for-byte with `tests/target`. The program's runtime behavior is irrelevant except where syntax shape affects formatting.

## Dependencies
Dependencies are primarily formatter subsystems matching the fixture topic: parser, AST visitor, rewrite implementations, comment preservation, list layout, indentation, and configuration handling. Any `mod` declarations point to sibling fixtures in the listed set.

## Integration Points
`src/test/mod.rs` includes this file via `get_test_files`, unless a skip rule excludes it. Its paired target file is the expected output oracle for rustfmt behavior.

## Risks
Fixture edits can unintentionally change the expected target diff. Some files intentionally include unusual comments, long lines, cfg/module structure, or unstable syntax; simplifying them may remove regression coverage.

## Test/Build Signals
A passing signal is an exact match between formatted output and the paired target file. Failures appear as system-test mismatches with context diffs.
