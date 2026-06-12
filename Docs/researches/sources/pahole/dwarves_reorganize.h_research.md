# Research: sources/pahole/dwarves_reorganize.h

## Purpose
`dwarves_reorganize.h` is the public interface for the structure/class layout reorganization helpers implemented in `dwarves_reorganize.c`. It exposes routines that adjust member offsets, repair alignment after edits, and run the member-packing pass.

## Important APIs/Data Structures
- Forward declarations: `struct class`, `struct cu`, and `struct class_member` keep the header lightweight and avoid pulling in the full DWARF type model.
- `class__subtract_offsets_from()` and `class__add_offsets_from()` adjust offsets for members after a selected member.
- `class__fixup_alignment()` repairs layout alignment and final padding using compile-unit address-size information.
- `class__reorganize()` is the main packing/reordering API and accepts a verbosity flag plus output stream for diagnostics.

## Control Flow
The header has no executable control flow. Callers include it, pass class/member objects from the dwarves model, and receive in-place mutations to the class layout.

## Dependencies
It depends only on `<stdint.h>` for fixed-width sizes and `<stdio.h>` for `FILE`. The full definitions for `class`, `cu`, and `class_member` are intentionally supplied by other dwarves headers at implementation or caller sites.

## Integration Points
This header connects layout analysis/printing code to the reorganization implementation. It is especially relevant to tools that want to display possible packing changes or mutate class layouts before emitting them.

## Risks
The API mutates class/member offsets in place, so callers must ensure class hole metadata is current or expect the implementation to recalculate it. The `uint16_t size` arguments bound offset adjustments to 16-bit sizes, which matches existing member fields but is a risk for very large layouts.

## Test/Build Signals
Successful compilation of users of this header verifies that callers provide complete definitions elsewhere and that `FILE` is available. Behavioral validation requires layout-specific tests exercising member offset changes, padding updates, and verbose output from `class__reorganize()`.
