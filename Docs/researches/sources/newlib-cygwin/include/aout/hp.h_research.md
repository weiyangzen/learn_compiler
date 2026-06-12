# Research: sources/newlib-cygwin/include/aout/hp.h

## Purpose
This obsolete header defines an HP-UX-specific `struct exec` layout and associated macros for HP 9000 series a.out files. It adapts generic GNU a.out macros to HP's native header field ordering and machine IDs.

## Important APIs/Data Structures
`struct exec` contains HP fields including `a_machtype`, `a_magic`, text/data/bss sizes, relocation sizes, entry point, symbol size, and several HP-specific spare fields. The file defines `__STRUCT_EXEC_OVERRIDE__` before including `../a.out.gnu.h` so the generic header does not redefine `struct exec`. It overrides `N_MAGIC`, `N_MACHTYPE`, `N_SET_MAGIC`, `N_SET_MACHTYPE`, `N_BADMAG`, `_N_BADMACH`, `_N_HDROFF`, and `SEGMENT_SIZE`. Valid machine IDs are `HP98x6_ID` and `HP9000S200_ID`.

## Control Flow
Behavior is controlled by include guards and macro overrides. If `__GNU_EXEC_MACROS__` is not already set, it defines the HP layout, includes the generic GNU a.out definitions, then replaces generic accessors with HP field accessors and validates both magic and machine type.

## Dependencies
It depends on `../a.out.gnu.h`, generic magic validation through `_N_BADMAG`, and consumers that understand `struct exec`. It assumes `SEGMENT_SIZE` of `0x1000` and computes `_N_HDROFF` from that segment size and `sizeof(struct exec)`.

## Integration Points
This header is a target adapter for HP-UX a.out handling. It allows generic a.out code to use standard macro names while the underlying structure layout matches HP-UX expectations.

## Risks
The header is explicitly obsolete and designed around native HP execution compatibility. Include ordering is delicate because it intentionally allows repeated inclusion but only under specific macro states. Machine ID validation will reject otherwise plausible files if HP variants are not represented by the two constants.

## Test/Build Signals
Signals include successful compilation with `a.out.gnu.h`, correct `sizeof(struct exec)` assumptions for HP targets, accepted machine IDs, and correct header offset calculation. Binary tests should compare parsed HP-UX headers against known field offsets.
