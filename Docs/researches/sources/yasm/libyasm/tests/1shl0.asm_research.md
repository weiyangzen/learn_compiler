# Research: sources/yasm/libyasm/tests/1shl0.asm

## Purpose

`1shl0.asm` is a minimal expression/codegen fixture for the value `1 << 0` emitted as a doubleword.

## Important APIs/Data Structures

The fixture uses NASM-style `dd` data emission and the expression evaluator's shift operator.

## Control Flow

Assembly parses one data directive, folds `(1<<0)` to integer 1, and emits a 32-bit little-endian value.

## Dependencies

It depends on the parser, expression folding, integer value handling, and raw binary object output used by `libyasm_test.sh`.

## Integration Points

The test is listed in `Makefile.inc` as extra distributed input and is run through the binary output harness.

## Risks

A regression in shift identity folding, precedence, or zero-shift handling would change the emitted bytes despite the source being tiny.

## Test and Build Signals

The expected signal is a matching `.hex` output for `dd 1`. The test also confirms that the general libyasm assembly harness accepts expression-only data fixtures.
