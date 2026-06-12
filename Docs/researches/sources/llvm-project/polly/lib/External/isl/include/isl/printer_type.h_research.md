# Research: sources/llvm-project/polly/lib/External/isl/include/isl/printer_type.h

## Purpose
`printer_type.h` forward-declares the opaque `isl_printer` type so headers can mention printer pointers without including the full printer API.

## Important APIs/Data Structures
It declares `struct isl_printer` and typedefs it to `isl_printer` inside an `extern "C"` block for C++ compatibility.

## Control Flow
There is no runtime flow. It is a type-only header.

## Dependencies
The header has no external includes. It only uses C/C++ linkage guards.

## Integration Points
`list.h` includes it for generated list printer declarations, and many object type headers rely on it to avoid heavier dependencies. Full printer operations are declared in `printer.h`.

## Risks
Consumers can only pass pointers with this header; they cannot allocate, free, or configure printers without `printer.h`. Include-order issues are minimal because the type is opaque.

## Test/Build Signals
Standalone C and C++ inclusion tests are sufficient, plus combined inclusion with `printer.h` to ensure no duplicate declarations.
