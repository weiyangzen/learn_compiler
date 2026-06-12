# Research: sources/newlib-cygwin/include/vms/lbr.h

## Purpose
Defines Alpha VMS library file external structures, including library headers, index descriptors, index blocks, record file addresses, module headers, data blocks, long-key blocks, and update history records.

## Important APIs/Data Structures
Major records include `vms_lhd`, `vms_idd`, `vms_indexdef`, `vms_rfa`, `vms_idx`, `vms_elfidx`, `vms_lhs`, `vms_lns`, `vms_datadef`, `vms_kbn`, `vms_mhd`, `vms_luh`, `vms_luhdef`, and `vms_leh`. Macros define sanity IDs, library types, major IDs, block sizes, index flags, RFA sentinel, module-header flags, and update-history constants.

## Control Flow
Library readers validate the header, read index descriptors, traverse index blocks and RFAs, resolve keys to module/data records, and follow list heads/nodes for grouped weak/global symbols.

## Dependencies
Standalone external-format header, linked conceptually with `dcx.h` for compressed library data.

## Integration Points
Used by BFD VMS archive/library support to list members, resolve symbols, and extract object records.

## Risks
VBN/RFA addressing is block-based and 1-based. Variable key lengths and long-key chunks require careful bounds checking. Version 3 and later ELF index formats differ.

## Test/Build Signals
Tests should cover library type/magic validation, index traversal, weak/group symbol lookup, long keys, deleted/replaced update history, DCX map pointers, and malformed RFAs.
