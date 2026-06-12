# Research: sources/nasm/travis/test/apx-shifts.json

## Purpose
This JSON descriptor registers the APX promoted-shift fixture with the NASM binary test harness.

## Important APIs/Data Structures
The file contains two entries. The source entry defines `id: "apx-shifts"`, `format: "bin"`, `source: "apx-shifts.asm"`, `option: "-O0 -DSRC"`, and output `apx-shifts.bin`. The reference entry uses `ref: "apx-shifts"`, `option: "-O0 -DBIN"`, and `update: false`.

## Control Flow
The harness runs a source assembly pass and a byte-reference assembly pass against the same ASM fixture. The descriptor's only control choice is which preprocessor define is passed to the file.

## Dependencies
It depends on the NASM test framework's binary comparison behavior and on `apx-shifts.asm` providing `SRC`/`BIN` macro branches. The source pass also depends on APX shift instruction support in NASM.

## Integration Points
The descriptor exposes this fixture as `apx-shifts` in CI logs and suite manifests. It connects the generated `apx-shifts.bin` artifact to the reference pass declared by `ref`.

## Risks
The descriptor can invalidate the test if the options are changed asymmetrically. Keeping `-O0` on both passes helps ensure the comparison checks encoding selection rather than optimizer decisions.

## Test/Build Signals
Passing means both source and reference expansions assemble and compare exactly. A mismatch should be investigated in the APX shift fixture or the assembler's APX/REX2/EVEX encoding paths.
