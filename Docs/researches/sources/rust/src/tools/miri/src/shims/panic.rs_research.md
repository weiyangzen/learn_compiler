# Research: sources/rust/src/tools/miri/src/shims/panic.rs

## Purpose
This file contains helper functions for starting Rust panics from inside the interpreter and forwarding MIR assertion failures to the appropriate lang items.

## Important APIs/Data Structures
The `EvalContextExt` trait exposes `start_panic`, `start_panic_nounwind`, and `assert_panic`. These functions use rustc lang items for `panic`, `panic_nounwind`, `panic_bounds_check`, `panic_misaligned_pointer_dereference`, and other assertion-specific panic functions.

## Control Flow
`start_panic` and `start_panic_nounwind` allocate a deduplicated string payload, resolve the corresponding lang item, and call it with a root continuation. `assert_panic` pattern-matches selected `AssertKind` variants that require arguments, evaluates those operands, and calls the matching lang item. Other assertions call the panic function returned by `msg.panic_function()`.

## Dependencies
The module depends on rustc MIR assert messages, lang-item lookup, instance construction, `ExternAbi::Rust`, and Miri function-call scheduling.

## Integration Points
The interpreter's assertion handling and shim code can use this extension to enter normal Rust panic machinery instead of directly terminating. The unwind action supplied by the caller determines whether unwinding or unreachable behavior is used.

## Risks
Missing lang items would panic through `unwrap` or `require_lang_item`. Operand evaluation for bounds or alignment panics must preserve the values expected by standard panic lang items. `panic_nounwind` intentionally uses an unreachable unwind action.

## Test/Build Signals
Tests should cover normal panic, nounwind panic, bounds-check panics with index and length, misaligned pointer dereference panics, other assertion kinds, and correct behavior for unwind versus abort configurations.
