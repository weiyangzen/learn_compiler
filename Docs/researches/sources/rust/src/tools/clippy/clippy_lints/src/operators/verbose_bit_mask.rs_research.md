# Research: sources/rust/src/tools/clippy/clippy_lints/src/operators/verbose_bit_mask.rs

## Purpose

Detects verbose bit masks of the form `x & ((1 << n) - 1) == 0` and suggests `x.trailing_zeros() >= n` when the mask exceeds a configured threshold.

## Important APIs/Data Structures

`check` matches equality where the left side is a bit-and expression with a literal mask and the right side is literal zero. It uses `count_ones` and zero-count properties to identify contiguous low-bit masks.

## Control Flow

The function requires `==`, `left & literal`, `right == 0`, a mask whose zeros are all leading zeros, and a value greater than the configured threshold. It then suggests `receiver.trailing_zeros() >= mask.count_ones()`.

## Dependencies

Depends on HIR literals, packed integer literals, `Sugg`, diagnostics, and the threshold field configured in `Operators`.

## Integration Points

Called by `Operators::check_expr` for binary expressions with `verbose_bit_mask_threshold` from `Conf`.

## Risks

The suggestion is marked maybe-incorrect because the exact semantics can depend on integer width and signedness. Only one operand ordering is matched.

## Test/Build Signals

Signals include UI tests for threshold behavior, contiguous masks, zero right side, nonmatching masks, signed/unsigned receivers, and suggestion formatting.
