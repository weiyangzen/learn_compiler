# Research: sources/rust-clippy/tests/ui/format_push_string_unfixable.rs

## Purpose
This UI test exercises `clippy::format_push_string` coverage for format push string unfixable scenarios. Compiletest directives in the file further constrain how the test is built or compared.

## Important APIs/Data Structures
- Lint targets: clippy::format_push_string
- Functions: u8vec_to_hex, other_cases, main, foo, bar
- API families used: format!/println!/write! family, collection APIs, numeric casts/arithmetic

## Control Flow
- Entry/driver functions include main, foo, which group positive and negative lint examples.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![warn(clippy::format_push_string)]
- Imports: std::fmt::Write
- Compiletest directives: no-rustfix

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::format_push_string, allowing the harness to run the focused scenario without external setup.
- Module declarations such as issue9493, import_write, push_str, not_imported, not_imported_and_not_imported, not_imported_and_imported define local integration boundaries for item ordering and name resolution.

## Risks
- Marked as an unfixable UI case; suggestion applicability and span selection are intentionally fragile.

## Test/Build Signals
- Source size: 144 lines, 4145 bytes.
- File-level `//@` directives specify compile flags, revisions, aux crates, or normalization signals: no-rustfix.
- Lint levels are declared with crate attributes, including #![warn(clippy::format_push_string)].
- No source-side expectation comments were detected; expected output is implied by the active lint attributes and code patterns.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
