# Research: sources/rust/compiler/rustc_borrowck/src/borrowck_errors.rs

## Purpose
This file centralizes constructors for many borrow checker diagnostics. Methods on `MirBorrowckCtxt` build typed or formatted `Diag` values for moves, borrows, assignments, lifetimes, coroutine yields, destructor interactions, and closure captures.

## Important APIs/Data Structures
- `MirBorrowckCtxt::dcx` exposes the diagnostic context.
- Error constructors include `cannot_move_when_borrowed`, `cannot_use_when_mutably_borrowed`, `cannot_mutably_borrow_multiply`, `cannot_reborrow_already_borrowed`, `cannot_assign_to_borrowed`, and many lifetime-related helpers.
- `borrowed_data_escapes_closure` is a standalone diagnostic constructor.
- Diagnostics use rustc error codes such as `E0382`, `E0384`, `E0499`, `E0500`, `E0501`, `E0502`, `E0503`, `E0506`, `E0507`, `E0508`, `E0509`, `E0510`, `E0515`, `E0521`, `E0524`, `E0594`, `E0596`, `E0597`, `E0626`, `E0712`, `E0713`, and `E0716`.

## Control Flow
Each method constructs a diagnostic with a primary span and then adds labels or suggestions based on input spans and context. Some functions branch on repeated span equality to tailor loop diagnostics, on optional end spans to show where a borrow ends, or on type/coroutine kind to choose wording and suggestions.

## Dependencies
The file depends on `rustc_errors` diagnostic builders, HIR coroutine/closure information, type and span data from `rustc_middle`, and the `MirBorrowckCtxt` fields such as inference context and MIR body.

## Integration Points
Borrow checking conflict detection and lifetime error reporting call these constructors before adding more context or emitting. Some diagnostics use structured session diagnostics, while others are built with `struct_span_code_err!`.

## Risks
Small wording or label changes affect many UI baselines. Several methods accept preformatted descriptions, so callers are responsible for producing precise place names and avoiding duplicated wording. `cannot_move_out_of_interior_noncopy` span-bugs if called for an unexpected type.

## Test/Build Signals
Borrow checker UI tests are the main signal, especially diagnostics for multiple mutable borrows, moved values, immutable assignment, closure capture conflicts, coroutine yields, temporaries dropped while borrowed, and references to locals.
