# Research: sources/rust/src/tools/clippy/tests/ui/if_same_then_else2.rs

## Purpose
This Clippy UI test fixture exercises if/else arms with identical bodies. It is intentionally small and diagnostic-oriented: the file sets lint levels, constructs representative Rust code, and relies on compiletest annotations or stderr baselines to verify Clippy behavior. Source comments/directives highlight cases such as: Same NaNs; False positive `if_same_then_else`: `let (x, y)` vs. `let (y, x)`; see issue #3559.; Issue #7579.

## Important APIs/Data Structures
- Clippy lint gates: `clippy::if_same_then_else`, `clippy::disallowed_names`, `clippy::collapsible_else_if`, `clippy::equatable_if_let`, `clippy::collapsible_if`, `clippy::ifs_same_cond`, `clippy::needless_ifs`, `clippy::needless_return`, `clippy::single_element_loop`, `clippy::branches_sharing_code`.
- Callable entry points and helpers include `if_same_then_else2`, `main`.
- No notable macro calls are central to the fixture beyond ordinary Rust syntax.

## Control Flow
- `main` is the primary driver and sequences the lint-triggering expressions so compiletest can compare diagnostics at stable spans.
- Loop bodies provide repeated access patterns that distinguish acceptable iteration from linted forms.
- Conditional branches are used to compare linted and non-linted control-flow shapes.

## Dependencies
- The fixture mostly depends on the Rust standard library plus the Clippy lint driver used by UI tests.

## Integration Points
- Integrated through Clippy compiletest UI infrastructure: the source file is compiled with the declared lint configuration and diagnostics are matched against expected output.
- Inline diagnostic markers are present (6 marker-bearing lines), making span stability part of the contract.

## Risks
- Small syntax changes can move spans and invalidate UI stderr expectations even when the lint logic is unchanged.

## Test/Build Signals
- Source size: 158 lines, 139 nonblank lines. This report was derived from the listed source file only.
- Primary build signal is whether the listed Clippy lint diagnostics are emitted, suppressed, or fixed exactly as expected: `clippy::if_same_then_else`, `clippy::disallowed_names`, `clippy::collapsible_else_if`, `clippy::equatable_if_let`, `clippy::collapsible_if`, `clippy::ifs_same_cond`, `clippy::needless_ifs`, `clippy::needless_return`, `clippy::single_element_loop`, `clippy::branches_sharing_code`.
- Inline annotations provide 6 local diagnostic expectations for stderr comparison.
