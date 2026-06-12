# Research: sources/rust/library/core/src/iter/adapters/by_ref_sized.rs

## Purpose
This file defines `ByRefSized`, an internal adapter like `Iterator::by_ref` but requiring a sized iterator reference so generic methods can be forwarded more directly. It exists to avoid performance costs from ordinary `&mut Iterator` adapter layers in hot paths.

## Important APIs/data structures
`ByRefSized<'a, I>(pub &'a mut I)` is a tuple wrapper. It implements `Iterator` by forwarding `next`, `size_hint`, `advance_by`, `nth`, `try_fold`, and an ownership-consuming `fold` through `I::try_fold`. It implements `DoubleEndedIterator` by forwarding `next_back`, `advance_back_by`, `nth_back`, `try_rfold`, and an ownership-consuming `rfold` through `I::try_rfold`.

## Control flow
All ordinary methods use UFCS-style calls (`I::next(self.0)`) to avoid accidentally dispatching to blanket implementations on `&mut Iterator`. For `fold` and `rfold`, the wrapper consumes itself but cannot consume the underlying iterator, so it emulates folding through `try_fold`/`try_rfold` wrapped in `NeverShortCircuit`.

## Dependencies
The implementation depends on `crate::num::NonZero` and `crate::ops::{NeverShortCircuit, Try}`. It is marked `std_internals` and is used by adapters that need a reversible borrowed iterator without losing static dispatch.

## Integration points
`array_chunks.rs` uses `ByRefSized(&mut self.iter).rev()` when forming chunks from the back. Other internal adapters can use it when `by_ref` would introduce less favorable dispatch or benchmarking regressions.

## Risks
Because this is an internal forwarding adapter, the main risk is accidentally changing dispatch behavior or failing to forward a specialized method, which can regress performance or semantics such as short-circuiting. The wrapper also exposes its inner mutable reference publicly within the crate, so callers must avoid aliasing misuse.

## Test/build signals
Iterator conformance tests should compare `ByRefSized` behavior with direct iterator calls for forward and backward methods. Performance/codegen benchmarks are important because the adapter exists specifically to preserve optimization. Compile signals include trait-bound failures if a forwarded method changes signature.
