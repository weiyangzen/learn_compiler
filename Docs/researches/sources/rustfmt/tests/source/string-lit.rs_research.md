# Research: sources/rustfmt/tests/source/string-lit.rs

## Purpose
Rustfmt source fixture covering the file-specific syntax mix so formatter output can be compared against the expected target fixture. The file is a source-side rustfmt test input with 61 logical lines, 2454 bytes, and a maximum line length of 224 characters. Key formatting pressure points detected here are: attributes, comments/doc comments, macro definitions or invocations, pattern or match formatting, control-flow expressions, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `main`, `issue682`, `issue716`, `issue_1282`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations `println`.
- Attributes/directives present in the syntax stream include: `#[link_args = "-s NO_FILESYSTEM=1 -s NO_EXIT_RUNTIME=1 -s EXPORTED_RUNTIME_METHODS=[\"_malloc\"] -s NO_DYNAMIC_EXECUTION`.
- Test/config directives observed near the top of the file: `// rustfmt-format_strings: true`.

## Control Flow
The fixture includes match arms, break expressions. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.
Named function bodies or signatures such as `main`, `issue682`, `issue716`, `issue_1282` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.
- The file contains non-ASCII text, so formatter behavior must preserve Unicode byte content while adjusting layout.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/string-lit.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/string-lit.rs_research.md`.
- Parsed surface metrics: 4 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 1 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
