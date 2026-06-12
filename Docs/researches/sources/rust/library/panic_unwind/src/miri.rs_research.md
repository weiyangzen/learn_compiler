# Research: sources/rust/library/panic_unwind/src/miri.rs

## Purpose

`miri.rs` implements panic unwinding for Miri by handing a pointer-sized boxed payload to the interpreter-provided unwind primitive.

## Important APIs and Data Structures

- `Payload` is `Box<Box<dyn Any + Send>>`, making the propagated value pointer-sized.
- The external Rust ABI function `miri_start_unwind(payload: *mut u8) -> !` starts interpreter-managed unwinding.
- `panic` boxes the panic payload one extra level and passes it to Miri.
- `cleanup` reverses that boxing and returns the original `Box<dyn Any + Send>`.

## Control Flow

`panic` receives a boxed payload, wraps it in another box, converts it to a raw `*mut u8`, and calls the diverging Miri runtime function. `cleanup` receives exactly that raw pointer after Miri unwinding reaches a catch site, reconstructs the outer box, and moves out the inner payload.

## Dependencies

The file depends on `alloc::boxed::Box`, `core::any::Any`, and the Miri-provided `miri_start_unwind` symbol.

## Integration Points

`panic_unwind::src/lib.rs` selects this backend under `miri`, including Windows Miri where funclet-based unwinding is unsupported. It provides a simplified interpreter-aware backend instead of relying on native platform unwind ABIs.

## Risks

The contract that the pointer passed to `miri_start_unwind` is the pointer later supplied to `cleanup` is essential. Any mismatch in boxing shape or pointer ownership would leak or corrupt the panic payload.

## Test and Build Signals

Miri runs of `catch_unwind` tests should recover the original payload through this backend. Compile success under Miri cfg should not require native platform unwind symbols.
