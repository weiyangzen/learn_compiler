# Research: sources/rust/library/core/src/iter/adapters/step_by.rs

## Purpose
Implements `StepBy<I>`, the adapter behind `Iterator::step_by`, yielding every `step`th source element.

## Important APIs/data structures
- `StepBy<I> { iter, step_minus_one, first_take }` stores a preprocessed source, `step - 1`, and whether the first element is still due.
- `original_step` reconstructs a nonzero step from the invariant that `step_minus_one != usize::MAX`.
- `SpecRangeSetup`, `StepByImpl`, and `StepByBackImpl` specialize behavior, especially for integer ranges.
- Macros `spec_int_ranges` and `spec_int_ranges_r` implement unsigned range optimizations per pointer width.

## Control flow
- Constructor asserts `step != 0` and lets range specializations rewrite the inner range into an iteration counter.
- Generic `next` yields the first item directly, then uses `nth(step_minus_one)`.
- Generic `nth` handles large multiplication and overflow by chunking advancement.
- Folds use `from_fn` wrappers around repeated `nth`/`nth_back`.
- Reverse iteration computes the correct last stepped index from exact remaining length.
- Range specializations count remaining yields in `range.end` and use wrapping arithmetic for final unused increments.

## Dependencies
- Uses `intrinsics`, `from_fn`, `Range`, `NonZero`, `Try`, `TrustedLen`, and `TrustedRandomAccess`.

## Integration points
- Re-exported as `StepBy`.
- Created by `Iterator::step_by`.
- Trusted length is available for trusted random-access sources and integer range specializations.

## Risks
- Step arithmetic is overflow-prone; invariants around `step_minus_one`, `original_step`, and `nth` chunking are critical.
- Range preprocessing is lossy; all public methods for specialized ranges must remain consistently specialized.
- Reverse stepping relies on exact-size length and correct `next_back_index`.
- Signed ranges are intentionally not covered by the current specialization macros.

## Test/build signals
- Tests should cover `step == 0` panic, step sizes larger than length or integer type, forward/reverse iteration, `nth`, `nth_back`, folds, range specializations, and 16/32/64-bit cfg paths.
- Build signals include specialization traits, pointer-width macro cfgs, and trusted-length bounds.
