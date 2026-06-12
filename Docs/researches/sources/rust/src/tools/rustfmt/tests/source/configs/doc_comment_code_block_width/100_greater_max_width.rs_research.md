# Research: sources/rust/src/tools/rustfmt/tests/source/configs/doc_comment_code_block_width/100_greater_max_width.rs

## Purpose
Configuration-specific rustfmt source fixture for `max_width=50, format_code_in_doc_comments=true, doc_comment_code_block_width=100` behavior, preserving intentionally unformatted Rust syntax as the test input.

## Important APIs/Data Structures
Declared Rust items: `impl Test`, `const fn`. Rustfmt option markers: `max_width: 50`, `format_code_in_doc_comments: true`, `doc_comment_code_block_width: 100`. Fixture metrics: 17 lines, 10 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
No production execution flow is intended. The file is parsed as a rustfmt fixture under max_width=50, format_code_in_doc_comments=true, doc_comment_code_block_width=100; control-flow constructs inside it exist to exercise formatter decisions rather than application behavior.

## Dependencies
depends on the rustfmt config directive encoded in the file header or path.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `configs/doc_comment_code_block_width/100_greater_max_width.rs`. The path and header configure a specific rustfmt option variant for the fixture runner.

## Risks
the source is intentionally shaped for one rustfmt option; normalizing it by hand can invalidate the fixture; comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `max_width: 50`, `format_code_in_doc_comments: true`, `doc_comment_code_block_width: 100`.
