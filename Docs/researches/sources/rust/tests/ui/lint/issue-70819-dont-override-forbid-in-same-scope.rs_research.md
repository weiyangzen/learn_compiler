# Research: sources/rust/tests/ui/lint/issue-70819-dont-override-forbid-in-same-scope.rs

## Purpose
Exercises rustc lint behavior for `issue_70819_dont_override_forbid_in_same_scope` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![forbid(forbidden_lint_groups)], #![forbid(unused)], #![deny(unused)], #![warn(unused)], #![allow(unused)], #![deny(unused)]
- Declared Rust items include fn forbid_first, fn forbid_last, fn forbid_multiple, fn main.

## Control Flow
- Compiletest first applies directives such as compile-flags: -Z deduplicate-diagnostics=yes, expected diagnostic: ^ ERROR: warn(unused) incompatible with previous forbid, expected diagnostic: | WARNING being phased out.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags -Z deduplicate-diagnostics=yes
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: compile-flags: -Z deduplicate-diagnostics=yes.
- Expected diagnostics include expected ^ ERROR: warn(unused) incompatible with previous forbid, expected | WARNING being phased out.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
