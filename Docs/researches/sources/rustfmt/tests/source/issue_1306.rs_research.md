# Research: sources/rustfmt/tests/source/issue_1306.rs

## Purpose
Regression source fixture for the named rustfmt issue; it preserves the syntax pattern that previously needed stable formatting behavior. The file is a source-side rustfmt test input with 29 logical lines, 747 bytes, and a maximum line length of 118 characters. Key formatting pressure points detected here are: comments/doc comments, macro definitions or invocations, control-flow expressions, string/comment wrapping.

## Important APIs/Data Structures
- Functions: `foo`, `write_content`.
- Types and traits: structs none declared directly; enums none declared directly; traits none declared directly; type aliases none declared directly.
- Implementations and constants: impl targets none declared directly; consts none declared directly; statics none declared directly.
- Macros: definitions none declared directly; invocations `try`, `println`.
- Test/config directives observed near the top of the file: `// rustfmt-max_width: 160`, `// rustfmt-fn_call_width: 96`, `// rustfmt-fn_args_layout: Compressed`, `// rustfmt-trailing_comma: Always`, `// rustfmt-wrap_comments: true`.

## Control Flow
The fixture includes for loops. These constructs matter because rustfmt has to preserve expression boundaries while deciding whether branches, arms, and blocks fit on one line or need vertical layout.
Named function bodies or signatures such as `foo`, `write_content` provide the primary entry points for any contained expressions.

## Dependencies
- No direct `use` or `extern crate` dependencies were detected in this fixture.
- No direct module declarations were detected.

## Integration Points
This source file integrates with rustfmt through the formatter test harness that reads files under `tests/source` and compares formatted output against the corresponding `tests/target` expectation. Its path and filename are part of the test contract: issue-numbered files document regressions, while grouped directories exercise module discovery, configuration inheritance, or style-edition variants.

## Risks
- comment movement, markdown wrapping, and doc-comment normalization can change visible documentation or expected spacing.
- macro token trees may not parse like ordinary Rust expressions and can be damaged by over-eager rewriting.

## Test/Build Signals
- Source fixture path: `sources/rustfmt/tests/source/issue_1306.rs`.
- Generated report path: `Docs/researches/sources/rustfmt/tests/source/issue_1306.rs_research.md`.
- Parsed surface metrics: 2 functions, 0 structs, 0 enums, 0 traits, 0 impl blocks, 2 macro invocations, 0 import lines.
- Primary validation signal is rustfmt output comparison, not standalone compilation; many source fixtures intentionally contain partial, unstable, or formatting-focused code.
- Local directives should be honored before assuming default rustfmt settings.
