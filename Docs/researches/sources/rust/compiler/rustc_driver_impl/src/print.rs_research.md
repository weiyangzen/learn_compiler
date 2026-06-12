# Research: sources/rust/compiler/rustc_driver_impl/src/print.rs

## Purpose

`print.rs` defines safe printing macros for rustc driver output that convert stdout write failures into rustc fatal errors instead of panics.

## Important APIs/Data Structures

The macros are `safe_print!` and `safe_println!`. The backing function is `pub(crate) fn print(args: fmt::Arguments<'_>)`.

## Control Flow

The macros format arguments and delegate to `print`. `print` writes to `io::stdout()` using `write_fmt`; on error it raises `rustc_errors::FatalError`.

## Dependencies

The file depends on `std::fmt`, `std::io::Write`, and `rustc_errors::FatalError`.

## Integration Points

`rustc_driver_impl/src/lib.rs` imports these macros and blocks direct use of `print`/`println` in much of the driver. This keeps help/version/diagnostic-adjacent output from ICEing on broken pipes.

## Risks

The macros write to stdout directly and are not appropriate for outputs that must go through `sess.io.output_file`; `print_crate_info` explicitly avoids them for that reason. FatalError behavior is intentional but affects control flow on IO errors.

## Test/Build Signals

Build success confirms macro visibility and FatalError linkage. Tests could simulate broken stdout where possible and check formatting parity with normal `print!`/`println!`.
