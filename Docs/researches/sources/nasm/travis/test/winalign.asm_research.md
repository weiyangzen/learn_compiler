# Research: sources/nasm/travis/test/winalign.asm

## Purpose
This fixture checks Win64 COFF section alignment behavior based on BR3392692.

## Important APIs/Data Structures
It declares multiple sections: `.pdata rdata align=2`, `.rdata align=16`, `ultra`, `infra rdata`, `omega rdata align=1`, `.xdata`, and later reopens `ultra`, `infra`, and `omega` with different alignment or `sectalign 2`. Data is emitted with `dd`.

## Control Flow
The source linearly opens sections, emits three dwords in each, then reopens selected sections to test how attributes and alignment are merged or overridden.

## Dependencies
It depends on NASM section directive parsing, Win64/COFF output backend, `rdata` attributes, explicit `align=`, and `sectalign`.

## Integration Points
The paired JSON assembles this as `win64` with `-Ox`, targeting `winalign.obj` and marking `error` as `over`, which indicates expected overwrite/regeneration semantics in the fixture framework.

## Risks
COFF section attribute merging can be order-dependent. Reopening a section with different alignment risks warnings, incorrect alignment, or unstable object output.

## Test/Build Signals
The build signal is a stable `winalign.obj` with expected harness behavior for overwrite/update.
