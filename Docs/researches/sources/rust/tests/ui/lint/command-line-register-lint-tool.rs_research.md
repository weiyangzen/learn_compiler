# Research: sources/rust/tests/ui/lint/command-line-register-lint-tool.rs

## Purpose
Exercises rustc lint behavior for `command_line_register_lint_tool` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(register_tool)], #![register_tool(known_tool)]
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as compile-flags: -A known_tool::foo, check-pass.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- compile-flags -A known_tool::foo
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.

## Test/Build Signals
- Compiletest directives: compile-flags: -A known_tool::foo, check-pass.
- Passing signal is successful compiletest execution under the selected mode and target filters.
