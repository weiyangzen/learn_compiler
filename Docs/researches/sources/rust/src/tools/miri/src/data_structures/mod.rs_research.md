# Research: sources/rust/src/tools/miri/src/data_structures/mod.rs

## Purpose
This file is the module root for Miri-specific data structures. It exposes the small collection of custom maps used by memory and concurrency code.

## Important APIs and Data Structures
- `dedup_range_map` provides compact mutable range metadata.
- `mono_hash_map` provides a monotonic boxed hash map with stable shared references.
- `range_object_map` provides non-splittable range-object tracking for allocation subobjects.

## Control Flow
There is no runtime logic in this file. It only declares child modules.

## Dependencies
The file depends on the three sibling module files. Downstream users import the modules through `crate::data_structures`.

## Integration Points
This module root makes the data structures available to memory management, weak-memory emulation, allocation metadata, and any other Miri code that needs these custom collection semantics.

## Risks
Because this file only exposes modules, the main risk is omission: adding a new data-structure file without declaring it here makes it unavailable. Removing or renaming a module would break imports throughout Miri.

## Test and Build Signals
Compile checks are the primary signal for this file. Behavioral tests live in the child modules, especially range-map unit tests and integration users such as weak-memory store buffers.
