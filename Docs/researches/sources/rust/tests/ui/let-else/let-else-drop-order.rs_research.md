# Research: sources/rust/tests/ui/let-else/let-else-drop-order.rs
## Purpose
This UI test exercises `let ... else` parsing, type checking, borrow checking, divergence requirements, binding modes, and diagnostics. The file comment notes: Drop order tests for let else Mostly this ensures two things: 1. That let and let else temporary drop order is the same.

## Important APIs/Data Structures
Top-level declarations include struct `DropAccountant`, impl `DropAccountant`, fn `new`, fn `build_droppy`, fn `build_droppy_enum_none`, fn `new_list`, fn `push`, fn `print_table`, const `LINES`, fn `assert_all_equal_to`, fn `assert_equality_last_two_lists`, fn `get_comma_list`, struct `Droppy`, impl, plus 5 more. Relevant crate/item attributes include `allow(irrefutable_let_patterns)`, `allow(dead_code)`. Macro definitions or invocations are part of the public test surface for expansion or parsing.

Key declared items:
- `struct DropAccountant`
- `impl DropAccountant`
- `fn new`
- `fn build_droppy`
- `fn build_droppy_enum_none`
- `fn new_list`
- `fn push`
- `fn print_table`
- `const LINES`
- `fn assert_all_equal_to`
- `fn assert_equality_last_two_lists`
- `fn get_comma_list`
- ... plus 7 more.

## Control Flow
The test enters through `main`, constructing or referencing the declared items so the compiler must type-check, lay out, link, or diagnose them. The important branch is the refutable pattern: successful matches bind locals in the continuation, while the `else` block must diverge or emit the expected diagnostic.

## Dependencies
- `use std::cell::RefCell`
- `use std::rc::Rc`

## Integration Points
Runs under the Rust UI test harness from its source path; inline comments specify expected compile mode and diagnostics. Connects to parser recovery, HIR lowering, pattern usefulness/refutability checks, borrow checking, and diverging-expression typing.

## Risks
- the main risk is losing the exact compiler phase that currently triggers this regression test.

## Test/Build Signals
No explicit UI run directive is present; default UI compile-fail/check behavior is inferred by the harness and inline expectations. No inline `ERROR` markers were found in the listed source, suggesting a pass-style test or diagnostics captured externally by harness mode. The file uses Rust UI annotation comments, so span placement is part of the build signal.
