# Research: sources/nasm/test/alonesym-obj.asm

## Purpose
`alonesym-obj.asm` stresses OMF `.obj` public-symbol handling for many standalone global symbols after a large reserved region.

## Important APIs/Data Structures
The fixture declares section `DOS32DATA align=16 public use32 FLAT class=DOS32DATA`, globals `sym0000` through `sym0077` plus `s`, reserves `20000h` bytes, then defines each symbol with `resd 1`. Test metadata assembles with `-fobj` under `-O0` and `-Ox`.

## Control Flow
There is no executable control flow; the file builds a data-only section with many public symbol definitions and large offsets.

## Dependencies
It depends on NASM OMF backend segment attributes, `FLAT` grouping, public symbol emission, reserve handling, large offsets, and `.obj` record splitting.

## Integration Points
This fixture directly exercises `outobj.c` behavior through the test harness, producing `alonesym-obj.obj`.

## Risks
The large reserved gap and many publics can trigger record-continuation, offset-size, or PUBDEF ordering bugs. Any change to OMF grouping/class defaults may alter object records.

## Test/Build Signals
Passing signals include valid `.obj` output for both optimization modes, expected public symbols at correct offsets, and no unexpected diagnostics.
