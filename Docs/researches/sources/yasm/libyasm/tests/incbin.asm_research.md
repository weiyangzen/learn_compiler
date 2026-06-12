# Research: sources/yasm/libyasm/tests/incbin.asm

## Purpose

`incbin.asm` tests binary inclusion and large source buffering behavior.

## Important APIs/Data Structures

It uses `incbin "stamp-h1"` followed by many long comment lines intended to exceed a 1024-byte default bytecode/source buffer threshold.

## Control Flow

Assembly includes the raw contents of `stamp-h1`, ignores the comments, and emits the included bytes to the binary output.

## Dependencies

It depends on file lookup, `incbin` bytecode handling, binary output, parser comment skipping, and input buffering.

## Integration Points

The fixture runs through the standard `libyasm_test.sh` output harness and exercises file I/O paths used by real assembly sources.

## Risks

Path resolution, missing fixture files, or buffer-size assumptions can make the test environment-sensitive. Comments after `incbin` should not affect emitted data.

## Test and Build Signals

The expected `.hex` output should equal the included file contents, and the harness should handle the long source without truncation.
