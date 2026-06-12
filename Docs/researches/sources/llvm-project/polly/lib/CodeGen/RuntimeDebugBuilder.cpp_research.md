# Research: sources/llvm-project/polly/lib/CodeGen/RuntimeDebugBuilder.cpp

## Purpose
This file provides helper routines that emit runtime printing calls into generated LLVM IR for debugging, tracing, and performance reporting.

## Important APIs/data structures
`RuntimeDebugBuilder` implements `getPrintableString`, `getVPrintF`, `createPrinter`, `isPrintable`, `createCPUPrinterT`, `getPrintF`, `createPrintF`, and `createFlush`. It uses LLVM `PollyIRBuilder`, `Module`, `Function`, `Value`, `Type`, global strings, and C library calls `printf`, `vprintf`, and `fflush`.

## Control flow
Inputs are converted into a printf format string and a normalized argument list. Floating values are extended to double, small integers are sign-extended to 64 bits, normal pointers are printed as integer addresses, and address-space-4 pointers are treated as strings. `createCPUPrinterT` emits a `printf` call followed by `fflush(NULL)`.

## Dependencies
It depends on LLVM IR construction and standard C runtime printing symbols. It is used by `IslNodeBuilder` for trace/runtime-check diagnostics and by `PerfMonitor` for reports.

## Integration points
Generated debug output is embedded in the transformed program, not printed by the compiler. `getPrintableString` creates marker address-space strings expected by the formatter logic.

## Risks
The address-space-4 string marker is explicitly a FIXME and assumes CPU backends ignore or tolerate that address space. Integer formatting uses `%ld` after extension to i64, which is ABI-sensitive on unusual platforms. Non-printable types are rejected by assertion/unreachable behavior rather than graceful fallback.

## Test/build signals
Tests should inspect generated IR for `printf` and `fflush` declarations, format strings, integer/floating/pointer conversions, and trace output paths. Runtime tests should include string, pointer, i1/i32/i64, float, and double values.
