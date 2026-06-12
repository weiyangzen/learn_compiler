# Research: sources/pahole/dwarves_reorganize.c

## Purpose
`dwarves_reorganize.c` implements class/struct layout reorganization for pahole. It searches for holes, moves members into available padding, adjusts offsets, optionally handles bitfield packing when enabled at compile time, and repairs alignment/padding metadata after layout changes.

## Important APIs/Data Structures
- Public APIs from `dwarves_reorganize.h`: `class__subtract_offsets_from()`, `class__add_offsets_from()`, `class__fixup_alignment()`, and `class__reorganize()`.
- Internal movement helpers: `class__find_next_hole_of_size()`, `class__find_last_member_of_size()`, and `class__move_member()`.
- Optional bitfield helpers under `BITFIELD_REORG_ALGORITHMS_ENABLED`: bit-hole search, bit-member movement, bitfield type demotion, and member type fixups.
- Core data structures are `struct class`, `struct type`, `struct class_member`, `struct cu`, and intrusive `list_head` links from the dwarves model.

## Control Flow
`class__reorganize()` first computes holes with `class__find_holes()`. When bitfield algorithms are enabled it fixes/demotes bitfield types and repeatedly reorganizes bitfields until no further demotion occurs. The main byte-level pass computes a candidate alignment size, updates trailing padding, then repeatedly scans members for holes. For each hole it tries to move a later fitting member, or the final padded member, after the hole owner. If that pass leaves holes, it scans again from the tail using `class__find_last_member_of_size()`. Successful moves jump back to `restart` so hole metadata and offsets are recalculated before continuing.

## Dependencies
The file includes `list.h`, `dwarves_reorganize.h`, and `dwarves.h`. It depends heavily on dwarves model helpers such as `class__find_holes()`, `type__for_each_data_member()`, `class__for_each_member_continue()`, `class_member__name()`, `type__last_member()`, `cu__type()`, and type/base-type lookup routines.

## Integration Points
The implementation integrates with display code through verbose output to `FILE *fp`, including calls to `class__fprintf()` after moves when verbosity is high. It mutates the same class/member structures later consumed by printers, emitters, or analysis tools that reason about reduced holes and padding.

## Risks
The code mutates offsets, list order, class size, holes, and padding in place, so stale external references or cached layout data can become invalid. Comments mark some alignment logic as not thoroughly checked. Bitfield movement is disabled unless `BITFIELD_REORG_ALGORITHMS_ENABLED` is defined, and that disabled code contains architecture assumptions and warning comments. `class__move_member()` has subtle handling for moving from tail/padding and for grouped bitfields, making regressions likely around explicit alignment and zero-sized members.

## Test/Build Signals
Compilation validates the dwarves model macros and optional bitfield code paths only when the compile flag is enabled. Behavioral tests should compare before/after layouts for structs with ordinary holes, tail padding, explicit alignment, inheritance entries, bitfields, zero-sized arrays, and classes with no data members. Verbose output paths should be tested because they exercise integration with `class__fprintf()`.
