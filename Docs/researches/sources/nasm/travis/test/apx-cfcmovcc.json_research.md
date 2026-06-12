# Research: sources/nasm/travis/test/apx-cfcmovcc.json

## Purpose
This descriptor registers the APX `CFCMOVcc` binary fixture with the NASM test harness. It makes `apx-cfcmovcc.asm` assemble in both instruction mode and byte-reference mode.

## Important APIs/Data Structures
The file is a two-element JSON array. The primary object defines `id: "apx-cfcmovcc"`, `format: "bin"`, `source: "apx-cfcmovcc.asm"`, `option: "-O0 -DSRC"`, and a target output named `apx-cfcmovcc.bin`. The reference object uses `ref: "apx-cfcmovcc"`, `option: "-O0 -DBIN"`, and `update: false`.

## Control Flow
The harness reads the first entry to assemble the source expansion of the macro fixture. It reads the second entry as the reference pass, using the same source file but the opposite macro define. The reference is not updated automatically because the ASM file already contains the expected byte stream.

## Dependencies
This file depends on the test runner's JSON schema for `id`/`ref` pairs, binary format selection, and target output comparison. It depends indirectly on `apx-cfcmovcc.asm` honoring `SRC` and `BIN`.

## Integration Points
The descriptor is the integration point between the APX fixture and continuous testing. It gives the suite a stable test id and output name for conditional flag-consuming moves.

## Risks
A mismatch between `id` and `ref` would detach the reference pass from the source pass. Changing `-O0` could obscure whether mismatches come from instruction encoding or optimization-level behavior. Removing `-DBIN` from the reference entry would compare the fixture against itself instead of the byte literals.

## Test/Build Signals
A successful run assembles both JSON entries and confirms that `apx-cfcmovcc.bin` matches the reference bytes. Failures are meaningful for APX parser support, operand validation, or EVEX byte generation.
