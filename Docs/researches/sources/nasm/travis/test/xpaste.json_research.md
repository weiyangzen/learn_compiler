# Research: sources/nasm/travis/test/xpaste.json

## Purpose
This JSON registers the `xpaste.asm` preprocessor/encoding regression test.

## Important APIs/Data Structures
It defines `id` `xpaste`, `source` `xpaste.asm`, explicit `option` `-f bin -Ox`, and target `xpaste.bin`.

## Control Flow
Unlike many fixtures, the format is supplied inside the option string rather than the `format` field. The harness invokes NASM accordingly and compares the binary.

## Dependencies
It depends on the Travis JSON runner accepting explicit format options and on the adjacent source file.

## Integration Points
It provides coverage for token-paste-related behavior plus system instruction encodings.

## Risks
Because `format` is not a separate key, tooling that expects it may mishandle this fixture. Changing options could duplicate or conflict with `-f`.

## Test/Build Signals
Passing output is a matching `xpaste.bin`.
