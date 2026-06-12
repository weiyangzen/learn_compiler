# Research: sources/newlib-cygwin/include/vms/internal.h

## Purpose
Defines BFD host-side internal representations for Alpha VMS image section descriptors and section-descriptor maps.

## Important APIs/Data Structures
`vms_internal_eisd` stores decoded version, size, virtual address, flags, VBN, page-fault cluster, match control, and type. `vms_internal_gbl_eisd` extends it with global ident and name. `vms_internal_eisd_map` links descriptors with output file positions and a union of normal/global descriptor data.

## Control Flow
Readers decode external `vms_eisd` records into these internal forms, chain them in maps, process layout/output decisions, and later write them back if needed.

## Dependencies
Requires BFD types `bfd_vma` and `file_ptr` from including context.

## Integration Points
Used internally by the VMS BFD backend as the host-native counterpart to `vms/eisd.h`.

## Risks
Not a file-format ABI; using it for direct disk I/O would be wrong. Include order must provide BFD types. The linked-list map needs ownership discipline to avoid leaks.

## Test/Build Signals
Backend tests should compare external-to-internal decoding, global descriptor handling, map ordering, and output file position preservation.
