# Research: sources/yasm/modules/objfmts/bin/tests/multisect/multisect5.asm

## Purpose
Tests explicit `start`, explicit `vstart`, `follows`, `vfollows`, and virtual alignment across several synthetic sections.

## Important APIs/Data Structures
Uses `org 0x100`, `[map all]`, `section ... start=... vstart=...`, `follows=`, `vfollows=`, `valign=`, and `times`.

## Control Flow
Creates section pairs where followers inherit physical or virtual placement from predecessors, then creates aligned sections `sect6` through `sect8` and a final `vfollows` section.

## Dependencies
Depends on raw-binary layout math and map generation. The comment about a NASM bug documents a compatibility edge involving overlap.

## Integration Points
Executed by the multisect harness and compared against golden hex and map files.

## Risks
Alignment after a short predecessor is easy to compute from the wrong address space. Physical and virtual follower semantics must remain distinct.

## Test/Build Signals
Passing requires `multisect5.hex` and `multisect5.map` to match with no diagnostics mismatch.
