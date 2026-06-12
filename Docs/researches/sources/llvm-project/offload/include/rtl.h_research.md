# Research: sources/llvm-project/offload/include/rtl.h

## Purpose
This header declares translation-table data structures used to connect host offload entries with device-specific entries and images.

## Important APIs and Data Structures
`TranslationTable` stores a host table, device tables, per-device target images, per-device target entries, and cached per-device target tables. `HostEntriesBeginToTransTableTy` maps host entry begin pointers to translation tables. `TableMap` maps host pointers to a translation table and index; `HostPtrToTableMapTy` maps raw host pointers to `TableMap`.

## Control Flow
There are no functions here. Runtime registration code populates translation tables, assigns images to devices, and uses host pointer maps for fast host-to-device entry lookup.

## Dependencies
It depends on LLVM `SmallVector`, `omptarget.h`, C++ maps, and the offloading entry ABI type.

## Integration Points
`PluginManager` owns `HostEntriesBeginToTransTable` and `HostPtrToTableMap`. Device image registration, target table lookup, and kernel/global entry translation rely on these types.

## Risks
Raw pointer keys assume stable host entry storage. Incorrect table/index maintenance can launch the wrong device entry or fail to find registered globals.

## Test and Build Signals
Library registration, duplicate registration, multi-device image loading, and kernel lookup tests validate translation-table behavior.
