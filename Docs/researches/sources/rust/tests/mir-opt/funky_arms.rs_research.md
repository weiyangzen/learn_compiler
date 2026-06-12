# Research: sources/rust/tests/mir-opt/funky_arms.rs

## Purpose
This standalone test crate is a MIR optimization test focused on MIR dump expectations for compiler transformation behavior. It feeds small Rust constructs to the compiler so the test harness can compare generated or optimized MIR against embedded dump and check directives. Source comments identify the local concern as: A bug in const propagation (never reached master, but during dev of a PR) caused the `sign = Minus` assignment to get propagated into all future reads of `sign`. This is wrong because `sign` could also have `MinusPlus` value.

## Important APIs/Data Structures
- Defined items: function `float_to_exponential_common`; function `float_to_exponential_common_exact`; function `float_to_exponential_common_shortest`.
- Function surface: `float_to_exponential_common`, `float_to_exponential_common_exact`, `float_to_exponential_common_shortest`.
- Type and value anchors: None visible in this file.

## Control Flow
- Entry and helper functions: `float_to_exponential_common`, `float_to_exponential_common_exact`, `float_to_exponential_common_shortest`.
- Notable call-like expressions or macro invocations include `feature`, `sign_plus`, `propagation`, `precision`, `inline`, `unimplemented`.

## Dependencies
- `use` imports: `core::num::imp::flt2dec`; `std::fmt::{Formatter, Result}`.
- External crates: `core`.
- Unstable features enabled: `flt2dec`; `num_internals`.

## Integration Points
- EMIT_MIR targets: // EMIT_MIR_FOR_EACH_PANIC_STRATEGY; // EMIT_MIR_FOR_EACH_BIT_WIDTH; // EMIT_MIR funky_arms.float_to_exponential_common.GVN.diff
- Integrated with the MIR-opt compiletest suite, where `EMIT_MIR` artifacts and `CHECK` comments bind source constructs to expected MIR after specific passes.

## Risks
- MIR textual output and optimization pass names are sensitive to compiler-internal refactors; harmless lowering changes can require expectation updates.
- The small source snippets often encode edge cases, so simplifying apparently unused expressions can remove the condition being tested.

## Test/Build Signals
- Compiletest directives present: skip-filecheck.
- MIR dump expectations present (3 `EMIT_MIR` lines).
