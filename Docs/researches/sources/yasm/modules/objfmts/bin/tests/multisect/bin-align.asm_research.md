# Research: sources/yasm/modules/objfmts/bin/tests/multisect/bin-align.asm

## Purpose
Exercises alignment behavior in the raw binary object format across normal sections, sections with explicit file alignment, and sections with virtual alignment.

## Important APIs/Data Structures
Uses assembler directives `[map all binalign.map]`, `section`, `db`, `align`, `align=`, and `valign=`. The relevant data is section layout metadata rather than code symbols.

## Control Flow
Assembly emits one byte in `.text`, aligns to 8, emits another byte, switches to `.data`, aligns, then declares `.foo align=4` and `.bar valign=4` and applies `align 8` in each.

## Dependencies
Depends on the bin object format's section layout resolver and map-file generator. The test harness compares produced bytes and map output against golden files.

## Integration Points
Integrated through `bin_multi_test.sh`, which invokes `./yasm -f bin --mapfile=results/bin-align.map`.

## Risks
File alignment and virtual alignment can diverge; regressions may only appear in map offsets if object bytes remain small.

## Test/Build Signals
Expected signals are matching `.hex`, `.map`, and diagnostics. The fixture has an expected warning sidecar, so warning text is part of compatibility.
