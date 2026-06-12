# Research: sources/nasm/test/_file_.asm

## Purpose
`_file_.asm` is a regression fixture for NASM's `__FILE__` and `__LINE__` predefined tokens in binary output.

## Important APIs/Data Structures
The fixture uses `db __FILE__`, raw CRLF string escapes, and `dw __LINE__`. Its test metadata requests `-fbin`, output `_file_.bin`, and captures stdout/stderr plus the binary.

## Control Flow
Assembly emits the source file name twice, each followed by CRLF, then emits two line-number words. There is no runtime control flow.

## Dependencies
It depends on NASM preprocessing of `__FILE__` and `__LINE__`, string escape handling, and binary output encoding.

## Integration Points
`performtest.pl` reads the leading `;Testname` metadata and compares generated `_file_.bin` against golden output.

## Risks
Line-number expectations are sensitive to edits before the `dw __LINE__` lines. Filename normalization can vary if the harness changes how it invokes NASM.

## Test/Build Signals
The expected signal is stable `_file_.bin` content containing repeated file names and line-number words, with no assembler diagnostics.
