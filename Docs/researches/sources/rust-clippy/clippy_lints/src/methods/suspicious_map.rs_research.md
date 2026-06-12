# Research: sources/rust-clippy/clippy_lints/src/methods/suspicious_map.rs

## Purpose
Detects `.map(...).count()` where the mapping result is discarded.

## Important APIs/Data Structures
The entry point is `pub fn check`, receiving the final expression, the receiver of `count`, and the map argument.

## Control Flow
The check confirms that `count` is called on an iterator chain whose immediate input is `map`. It emits help explaining that `map` has no effect on the count unless side effects are intended.

## Dependencies
Uses iterator diagnostic item resolution, HIR expression references, and `span_lint_and_help`.

## Integration Points
Emits `SUSPICIOUS_MAP`. The parent method pass supplies the chain pieces.

## Risks
The closure may have intentional side effects. The lint therefore frames this as suspicious rather than a mechanical rewrite.

## Test/Build Signals
Tests should include pure map closures, side-effect closures, non-iterator maps, and chains where `map` output is consumed before counting.
