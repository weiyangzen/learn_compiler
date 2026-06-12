# Research: sources/valgrind/none/tests/amd64/pcmpstr64.c

## Purpose

This large amd64 test validates the core arithmetic and flag/index behavior of SSE4.2 `pcmpistri` string-comparison instructions. It compares hardware instruction results against a C reference implementation for many immediate-control modes and input patterns.

## Important APIs/Data Structures

The main data structure is `V128`, a union exposing a 128-bit value as `uChar[16]` and `uInt[4]`. The file defines flag bit shifts and masks for OSZACP extraction, plus `Bool`, `UInt`, `Int`, `UChar`, `Char`, and `ULong` aliases.

Important helpers include `clz32`/`ctz32` for bit-index selection, `expand` for turning a 16-character hex summary into reversed byte lanes, `zmask_from_V128` for identifying zero bytes, `try_istri` for running and printing hardware/reference comparisons, and `pcmpXstrX_WRK` for reference semantics. `pcmpXstrX_WRK_gen_output_fmt_I` applies polarity, index selection, ECX result generation, and OSZACP flag generation.

The file then defines repeated triplets for immediate values such as `4A`, `3A`, `08`, `18`, `1A`, `02`, `0C`, `12`, `44`, `00`, `38`, `46`, `30`, `40`, `42`, `0E`, `14`, `34`, `70`, `62`, `72`, and `10`: a hardware `h_pcmpistri_*`, a software `s_pcmpistri_*`, and an `istri_*` driver.

## Control Flow

`main` calls each `istri_*` driver. Each driver assigns matching hardware and software function pointers and invokes `try_istri` across curated 16-byte summaries. `try_istri` expands the summaries into `V128` values, calls both implementations, and prints the immediate, inputs, hardware result, software result, and a marker if they differ.

Each hardware function copies the two vectors into a local block, loads them with `movdqu`, executes `pcmpistri $imm8`, captures `%rcx` and flags via `pushfq`, and returns `(flags & 0x8D5) << 16 | (rcx & 0xFFFF)`. Each software function calls `pcmpXstrX_WRK` with implicit zero masks and the same immediate, then packs the reference flags and ECX value the same way.

## Dependencies

The file depends on `<string.h>`, `<stdio.h>`, `<assert.h>`, GNU inline assembly, XMM registers, `movdqu`, `pcmpistri`, and SSE4.2-capable assembly/execution. It also depends on C assertions to catch unsupported immediate modes in the reference path.

## Integration Points

This is a focused Valgrind amd64 executable test for SSE4.2 string comparison translation. It validates not only the instruction result but also the condition flags observed by guest code. The output integrates with expected stdout and highlights mismatches inline with `!!!!`.

## Risks

The software model intentionally supports only validated immediate values; extending tests requires updating the allowed switch and reference semantics. The reference currently handles I-format byte cases for equal-each, equal-any, equal-ordered, and ranges, not every theoretical PCMPxSTRx mode. Hardware functions are repetitive, so copy/paste mistakes in immediates or driver calls are possible. Flag packing, zero-byte validity masks, polarity handling, and least-versus-most-significant index selection are the most fragile semantics.

## Test/Build Signals

A passing run prints many `istri` lines where hardware and software hex results match and no `!!!!` marker appears. Build failures indicate missing SSE4.2 assembler support; runtime mismatches identify a specific immediate and input pair for debugging Valgrind's `pcmpistri` decoding, comparison arithmetic, ECX result, or OSZACP flags.
