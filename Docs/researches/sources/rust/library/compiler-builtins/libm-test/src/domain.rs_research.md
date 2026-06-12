# Research: sources/rust/library/compiler-builtins/libm-test/src/domain.rs

## Purpose

This module defines operation input domains used by libm-test generators and domain visualizations.

## Important APIs/Data Structures

`Domain<T>` models one dimension with `start`, `end`, and optional `check_points`. `EitherPrim<F, I>` represents float or integer domains. `get_domain` maps an `Identifier` and argument number to the appropriate domain by operation `BaseName`.

## Control Flow

Range helpers convert inclusive/exclusive/unbounded bounds into concrete float endpoints. Const domain arrays define common one-, two-, and three-argument domains, restricted inverse trig/log/sqrt domains, trig check points, gamma asymptote check points, and Bessel domains. `get_domain` matches every known base name to one of those arrays and returns the requested dimension.

## Dependencies

Dependencies are `std::ops::Bound`, formatting traits, libm support `Int`, and crate-level `BaseName`, `Float`, `FloatExt`, and `Identifier` types.

## Integration Points

Generators use this module to constrain random, spaced, and edge-case input selection by operation semantics.

## Risks

The domain table must stay exhaustive with generated `BaseName` variants. Some domains are approximations, such as unbounded shift counts or Bessel integer order, so additional generator restrictions may be needed elsewhere.

## Test/Build Signals

Signals are successful compilation against generated base-name enums and generator tests that produce valid cases for all operations.
