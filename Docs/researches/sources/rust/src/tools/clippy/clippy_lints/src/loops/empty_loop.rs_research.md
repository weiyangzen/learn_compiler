# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/empty_loop.rs

## Purpose
This helper implements the `EMPTY_LOOP` check for `loop {}` bodies that do nothing. It warns because such loops consume CPU cycles unless they are intentionally used in special runtime contexts.

## Important APIs/Data Structures
The helper exposes `check(cx, expr, loop_block)`. It uses HIR parent lookup to detect intrinsic function bodies and utility helpers `is_in_panic_handler` and `is_no_std_crate` to tailor behavior and help text.

## Control Flow
The check first suppresses loops generated for rustc intrinsic functions. It then tests whether the loop block has no statements and no tail expression and is not in a panic handler. If so, it emits a lint with help text. In `no_std` crates the help mentions using `panic!()` or a pause/sleep primitive; otherwise it specifically suggests `std::thread::sleep(..)`.

## Dependencies
Dependencies include parent `EMPTY_LOOP` lint constant from `loops`, HIR block/item metadata, intrinsic attributes, panic-handler detection, no-std detection, and Clippy diagnostics.

## Integration Points
The file is called by the aggregate `loops` pass and does not register directly with `lib.rs`. Its diagnostics depend on the parent loops module recognizing loop expressions.

## Risks
Some embedded or low-level code intentionally spins in empty loops. The help text acknowledges pause/sleep alternatives but cannot infer hardware-specific intent. Intrinsic and panic-handler suppressions avoid known generated/special cases.

## Test/Build Signals
Tests should cover plain empty loops, nonempty loops, panic handlers, no-std help text, intrinsic-generated loops, and macro contexts through the parent loops pass. Build signals are successful access to HIR attributes and crate environment utilities.
