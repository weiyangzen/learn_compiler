# Research: sources/rustfmt/tests/source/5131_crate.rs

## Purpose
This rustfmt source fixture exercises formatting behavior for `5131_crate.rs`. It contains intentionally styled or misstyled Rust syntax so the system test can compare rustfmt output against the matching target fixture.

## Important APIs/Data Structures
- Symbols declared: none detected.
- Module/use relationships: foo::a, foo::a, foo::b, foo::b as b2, foo::b::f, foo::b::g, foo::b::g as g2, foo::c.
- Leading context: rustfmt-imports_granularity: Crate.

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
