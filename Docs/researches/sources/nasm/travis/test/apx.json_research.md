# Research: sources/nasm/travis/test/apx.json

## Purpose
This descriptor registers the broad APX instruction fixture as a binary comparison test.

## Important APIs/Data Structures
The JSON array has two objects. The primary object defines `id: "apx"`, `description: "Test apx instructions"`, `format: "bin"`, `source: "apx.asm"`, `option: "-O0 -DSRC"`, and output `apx.bin`. The reference object uses `ref: "apx"`, `option: "-O0 -DBIN"`, and `update: false`.

## Control Flow
The test harness assembles `apx.asm` in source mode to produce `apx.bin`, then assembles it again in byte-reference mode. The ASM file's macro branches determine whether instructions or `db` bytes are emitted.

## Dependencies
It depends on the NASM test runner's JSON contract and the source fixture's macro defines. The `SRC` pass depends on a NASM build with broad APX support enabled in instruction tables and encoders.

## Integration Points
This descriptor is the suite entry point for the general APX fixture. Other APX descriptors in this work item cover focused condition and shift families; this one covers the broader instruction surface under the id `apx`.

## Risks
The descriptor must preserve the same optimization level for source and reference passes. A wrong `ref` or missing `BIN` define would make the comparison meaningless. Because `apx.asm` is broad, a descriptor-level failure can affect many APX feature areas at once.

## Test/Build Signals
A passing run assembles both entries and compares `apx.bin` to the reference expansion. Failures are strong signals for broad APX instruction encoding regressions or for broken harness wiring.
