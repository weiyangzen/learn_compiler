# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/fuzz.rs

## Purpose
This file contains infrastructure for fuzz testing parser and incremental reparse behavior. Its own header warns that fuzzing is not normally run and the code is likely bitrotted, but it still documents expected parser invariants.

## Important APIs/Data Structures
- `check_parser(text: &str)`: parses a full source file under the current edition and checks invariants.
- `CheckReparse`: input model for incremental reparse tests, containing original text, delete range, inserted text, and expected edited text.
- `CheckReparse::from_data`: decodes fuzz input bytes into a structured reparse case.
- `CheckReparse::run`: compares incremental reparse output against a full parse of edited text.
- Private `check_file_invariants`: currently validates block structure.

## Control Flow
`check_parser` parses input text with `SourceFile::parse` and calls `validation::validate_block_structure`.

`CheckReparse::from_data` expects UTF-8 data where the first line is delete start, the second is delete length, the third is inserted text, and the remaining lines are body text. It wraps body text in a `fn main` prefix/suffix, offsets the delete range by the prefix length, validates the range, and computes the expected edited text.

`run` parses original text, calls incremental `reparse`, validates the new tree, asserts reconstructed text equals the expected edited text, then parses the edited text from scratch and compares descendant node kind/range pairs. On mismatch it prints original, reparsed, and full-reparse trees before asserting debug equality.

## Dependencies
- Uses `std::str` and `FromStr`.
- Depends on `parser::Edition`.
- Depends on crate `AstNode`, `SourceFile`, `TextRange`, and `validation`.

## Integration Points
- Intended for fuzz harnesses targeting parser and reparser correctness.
- Exercises `SourceFile::parse`, `Parse::reparse`, syntax tree traversal, and validation.
- The comparison against full parse establishes the intended equivalence contract for incremental reparsing.

## Risks
- The file is explicitly marked bitrotten, so harness assumptions may lag behind current parser APIs or invariants.
- `from_data` accepts only a narrow line-based fuzz format and only one-line insert text.
- The descendant comparison checks kind and text range, but the parse-error comparison is commented out.
- Debug printing in fuzz failures can be noisy and is allowed through `clippy::print_stderr`.
- Prefix/suffix wrapping means it mainly tests edits inside a function body, not every Rust grammar context.

## Test/Build Signals
- Successful compilation ensures APIs still exist, but does not mean fuzz harness quality is current.
- Fuzz runs should fail if incremental reparse diverges from full reparse in node kind/range structure.
- `validate_block_structure` failures indicate parser tree invariants were violated.
- Re-enabling parse-error comparison would strengthen behavioral signals.
