# Research: sources/rust/tests/ui/pattern/usefulness/issue-71930-type-of-match-scrutinee.rs

## Purpose
This pattern usefulness and exhaustiveness UI test exercises regression coverage for issue-71930-type-of-match-scrutinee. It is a compiletest input whose source-level annotations define the expected compiler behavior for `sources/rust/tests/ui/pattern/usefulness/issue-71930-type-of-match-scrutinee.rs`.

## Important APIs/Data Structures
- Local declarations: `function f`, `function g`, `function h`, `function main`, `type alias of`.

## Control Flow
- Execution or type-checking enters through `f`, `g`, `main`, with compiletest validating diagnostics around annotated statements.
- The body contains 3 match expressions, 2 macros, which are the main points where the compiler path under test is exercised.

## Dependencies
- Compiletest directives: //@ check-pass.

## Integration Points
- Feeds the pattern usefulness checker through match arms, let/function patterns, constants, and enum/struct constructors; expected stderr locks down reachability and exhaustiveness wording.

## Risks
- Because this is a pattern usefulness and exhaustiveness UI test, small compiler changes can regress it by changing diagnostic spans, wording, or whether an annotated case is accepted.
- Pattern-matrix changes risk false unreachable reports, missed non-exhaustive witnesses, incorrect handling of empty/uninhabited types, guards, constants, ranges, or slice lengths.
- The filename marks a regression test; preserving the historical bug shape is important even if the code looks minimal.

## Test/Build Signals
- Found 1 compiletest directive(s), including `//@ check-pass`.
- No inline `//~` diagnostics were found; pass/fail likely depends on successful compilation, run-pass behavior, or external `.stderr`/`.stdout` expectations.
- The test is expected to type-check successfully without codegen/run requirements.
- Targeted validation command: `./x.py test sources/rust/tests/ui/pattern/usefulness/issue-71930-type-of-match-scrutinee.rs` (or the corresponding UI-test shard in the Rust test harness).
