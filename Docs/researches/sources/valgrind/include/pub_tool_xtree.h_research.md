# Research: sources/valgrind/include/pub_tool_xtree.h

## Purpose

This header defines the public XTree interface: a tree of stack traces with user-defined data attached to leaf execution contexts and aggregated through internal nodes. It supports resource profiling patterns such as memory consumption, where values are added and subtracted from call stacks and later emitted in callgrind/kcachegrind or Massif formats.

## Important APIs and Data Structures

- `struct _XTree` is opaque and created with `VG_(XT_create)`.
- `XT_init_data_t`, `XT_add_data_t`, and `XT_sub_data_t` are callbacks for initializing, adding to, and subtracting from node data.
- `XT_filter_IPs_t` lets callers select which IP range of an `ExeContext` appears in output.
- `Xecu` is a compact handle identifying an execution context plus associated data inside an XTree.
- Main mutation APIs are `VG_(XT_add_to_ec)`, `VG_(XT_sub_from_ec)`, `VG_(XT_add_to_xecu)`, and `VG_(XT_sub_from_xecu)`.
- Output APIs are `VG_(XT_callgrind_print)`, `VG_(XT_massif_open)`, `VG_(XT_massif_print)`, and `VG_(XT_massif_close)`.
- `Massif_Header` describes Massif snapshot metadata such as snapshot number, time, byte totals, peak/detailed flags, root-node description, and significance threshold.

## Control Flow

Callers create an XTree with allocation callbacks, data size, data reducer callbacks, and an optional IP filter. Adding or subtracting by `ExeContext` inserts the context if needed, initializes its data, then applies the reducer. When the caller already has an `Xecu`, it can update the existing entry more efficiently. Snapshots created by `VG_(XT_snapshot)` are frozen/read-only and share some storage with the original tree until all related trees are deleted. Output flows either to callgrind format through a value-to-string image callback or to Massif format through an open/print/close file lifecycle.

## Dependencies

The header includes `pub_tool_basics.h` and `pub_tool_execontext.h`. It also references `XArray` in the Massif open API for optional description arguments, so users must have the XArray type visible through the broader public header set. Filtering helpers depend on debug-info concepts such as `DiEpoch` and main/below-main detection.

## Integration Points

This API is a shared profiling substrate for tools that collect per-stack resource data. `VG_(XT_filter_maybe_below_main)` and `VG_(XT_filter_1top_and_maybe_below_main)` are ready-made integration helpers for hiding Valgrind/tool/allocator frames in user-facing reports. `VG_(XT_callgrind_print)` integrates with kcachegrind/callgrind consumers, while `VG_(XT_massif_print)` integrates with Massif-compatible snapshot viewers.

## Risks

- The reducer callbacks define semantics entirely; inconsistent add/sub behavior can make parent totals meaningless.
- Filtering affects output totals and visibility but not insertion or reducer calls, so hidden contexts still consume internal storage and update leaf data.
- Snapshots are read-only; accidental mutation attempts assert.
- `img_value` may return null to suppress output for a value, which can hide data if callbacks are too aggressive.
- Massif output with a null tree relies entirely on header totals and cannot produce detailed stack data.

## Test and Build Signals

Tests should create a small XTree with synthetic `ExeContext` values, verify add/sub aggregation, test `Xecu` reuse, assert that snapshots reject mutation, and validate filtering with zero selected IPs. Output tests should check callgrind event string/value alignment, Massif file open failure behavior, null-tree summary snapshots, detailed and peak headers, and significance threshold aggregation.
