# Research: sources/musl/src/internal/complex_impl.h

## Purpose
Provides an internal musl support declaration or helper implementation used by startup, syscalls, parsing, threading, dynamic linking, or architecture glue.

## Important APIs/Data Structures
This header exposes macros, declarations, and shared structures used by sibling sources. Visible macros include `_COMPLEX_IMPL_H`, `__CMPLX(x, y, t)`, `CMPLX(x, y)`, `CMPLXF(x, y)`, `CMPLXL(x, y)`; visible declarations include none visible in this file. The file has 23 source lines, so its build footprint is small within this subset.

## Control Flow
There is no standalone runtime control flow; the header contributes compile-time tables, macros, types, or declarations. Consumers include it and execute the table lookups or helper macros in their own control paths. Visible dependency hooks include none visible in this file.

## Dependencies
Direct includes: `complex.h`, `libm.h`.

## Integration Points
Used by multiple libc subsystems as private infrastructure; consumers rely on hidden symbols, inline helpers, or shared structure layout rather than public ABI exposure. The report is based only on this assigned source file's visible implementation and include list.

## Risks
The main risk is ABI drift: small changes to exported names, hidden declarations, constants, or errno behavior can affect many libc callers.

## Test/Build Signals
Build all dependent libc objects and run subsystem tests that exercise these private helpers through public APIs. Header changes should be validated by compiling every listed consumer that includes it directly or indirectly.
