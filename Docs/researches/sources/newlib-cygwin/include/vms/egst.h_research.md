# Research: sources/newlib-cygwin/include/vms/egst.h

## Purpose
Defines the Alpha VMS EGST global symbol definition variant used for GST-version symbols.

## Important APIs/Data Structures
`struct vms_egst` embeds `struct vms_egsy` as a common header, then adds value, two linkage-pair values, psect index, and counted symbol name storage.

## Control Flow
EGSD parsers dispatch to this layout when the entry type is `EGSD__C_SYMG`, decode the embedded symbol metadata, then read value and linkage-pair fields.

## Dependencies
Requires `struct vms_egsy` to be visible before use, so include ordering with `vms/egsy.h` matters.

## Integration Points
Used by VMS symbol-table readers handling global symbols with GST linkage metadata.

## Risks
The header does not include `egsy.h` itself. Misordered includes will fail compilation. Linkage-pair interpretation must handle 64-bit external fields correctly.

## Test/Build Signals
Build tests should include `egsy.h` before this header. Fixture tests should validate symbol flags, psect index, linkage-pair fields, and name-length handling.
