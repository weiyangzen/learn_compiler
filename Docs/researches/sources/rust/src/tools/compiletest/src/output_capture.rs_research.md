# Research: sources/rust/src/tools/compiletest/src/output_capture.rs

## Purpose

`output_capture.rs` abstracts console output destinations for test runner messages so executor threads can either print directly or capture output for JSON reporting.

## Important APIs and Data Structures

- `ConsoleOut` is a `Debug + RefUnwindSafe` trait with `write_fmt()`.
- `Stdout` and `Stderr` print to process stdout/stderr.
- `CaptureBuf` stores captured text behind a `Mutex<String>` and implements `ConsoleOut`.

## Control Flow

`executor::CaptureKind` chooses either direct console objects or a `CaptureBuf`. Runtest code writes through `&dyn ConsoleOut`. When a captured test completes, the executor consumes `CaptureBuf::into_inner()` and includes the bytes in JSON output.

## Dependencies

The file depends on `fmt`, panic unwind-safety traits, `Mutex`, and standard `print!`/`eprint!`.

## Integration Points

`executor.rs` is the direct consumer. `panic_hook.rs` provides a separate panic capture string that the executor forwards into the selected stderr sink.

## Risks

Captured output is UTF-8 `String` data converted to bytes later; binary output is not represented here. Mutex poisoning is tolerated by taking the inner value. Direct printing from multiple threads can still interleave when capture is disabled.

## Test and Build Signals

Signals include `--no-capture` showing runner output immediately, default captured output appearing in JSON failure records, and no unwind-safety compile errors for using trait objects inside `catch_unwind`.
