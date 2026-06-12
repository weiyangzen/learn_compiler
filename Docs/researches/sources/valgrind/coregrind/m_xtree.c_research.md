# Research: sources/valgrind/coregrind/m_xtree.c

## Purpose
Implements Valgrind's execution tree facility: a compact mapping from deduplicated `ExeContext` stack traces to tool-defined metric blobs, plus exporters for callgrind and massif-style reports.

## Important APIs/Data Structures
Public entry points include `VG_(XT_create)`, `VG_(XT_snapshot)`, `VG_(XT_delete)`, `VG_(XT_add_to_ec)`, `VG_(XT_sub_from_ec)`, `VG_(XT_callgrind_print)`, `VG_(XT_massif_open)`, `VG_(XT_massif_print)`, and stack filters. Core structures are `XTree`, shared `XT_shared`, per-context `xec`, massif `Ms_Ec`, and recursive `Ms_Group`.

## Control Flow
Creation allocates private metric storage and shared context tables. `find_or_insert` maps an `ExeContext` ECU to an `Xecu`, applies optional IP filtering, and initializes metric data. Snapshotting clones metric data while sharing context metadata. Export paths sort contexts by selected IPs, aggregate totals, and print either callgrind arcs or massif grouped trees.

## Dependencies
Uses core stacktrace, execontext, debuginfo, libc wrappers, XArray/hashtable-like storage, dedup pool allocation, options, and debug logging.

## Integration Points
Tools provide metric callbacks for init/add/sub/value formatting, and consumers read generated callgrind or massif files. Debuginfo drives file/function/line names and below-main filtering.

## Risks
`d4ecu2xecu` assumes ECU divisibility/layout. Shared sorting relies on a file-scope comparator context. Epoch comments flag imperfect debuginfo handling for massif. Incorrect filter bounds can hide or overrun stack frames.

## Test/Build Signals
Build should catch callback signature or type drift. Runtime coverage should compare callgrind/massif output stability, snapshot independence, filtered stack behavior, and zero/threshold massif cases.
