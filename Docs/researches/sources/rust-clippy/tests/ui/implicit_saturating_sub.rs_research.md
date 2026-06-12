# Research: sources/rust-clippy/tests/ui/implicit_saturating_sub.rs

## Purpose
This UI test exercises `clippy::assign_op_pattern`, `clippy::implicit_saturating_sub` coverage for implicit saturating sub scenarios. The crate-level attributes define the expected lint surface directly in the source.

## Important APIs/Data Structures
- Lint targets: clippy::assign_op_pattern, clippy::implicit_saturating_sub
- Functions: eq, sub_assign, main, regression_13524, with_side_effect, arbitrary_expression, issue16307, wrongly_unmangled_macros
- Structs: Mock
- Impl blocks: PartialEq<u32> for Mock, SubAssign<u32> for Mock
- Macros: test_big, test_little
- API families used: format!/println!/write! family, numeric casts/arithmetic, macros

## Control Flow
- Entry/driver functions include main, with_side_effect, issue16307, which group positive and negative lint examples.
- Macro definitions/invocations exercise expansion boundaries and ensure diagnostics respect generated spans.
- Branching constructs are part of the fixture and distinguish lintable cases from accepted control-flow variants.
- Loops or iterator chains provide the main behavioral path used by the lint under test.

## Dependencies
- Crate attributes: #![allow(unused_assignments, unused_mut, clippy::assign_op_pattern)]; #![warn(clippy::implicit_saturating_sub)]
- Imports: std::cmp::PartialEq; std::ops::SubAssign

## Integration Points
- Located under `sources/rust-clippy/tests/ui`, so it integrates as a Clippy UI/compiletest fixture whose diagnostics are compared against checked expectations.
- The active lint configuration is encoded in-source with clippy::assign_op_pattern, clippy::implicit_saturating_sub, allowing the harness to run the focused scenario without external setup.

## Risks
- Macro expansion and span hygiene are part of the expected behavior; diagnostics should avoid inappropriate machine suggestions inside generated code.

## Test/Build Signals
- Source size: 359 lines, 6167 bytes.
- Lint levels are declared with crate attributes, including #![allow(unused_assignments, unused_mut, clippy::assign_op_pattern)]; #![warn(clippy::implicit_saturating_sub)].
- Inline comments mark expected behavior, including: Lint; No Lint; issue #7831.
- No broader project files were inspected for this report; conclusions are limited to the listed source file.
