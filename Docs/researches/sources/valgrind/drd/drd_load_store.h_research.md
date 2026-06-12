# Research: sources/valgrind/drd/drd_load_store.h

## Purpose
`drd_load_store.h` declares DRD's load/store instrumentation interface and runtime memory-access helpers.

## Important APIs/Data Structures
The header declares configuration getters/setters for stack checking and first-race-only mode, the VEX instrumentation callback `DRD_(instrument)`, tracing helper `DRD_(trace_mem_access)`, runtime helpers `DRD_(trace_load)` and `DRD_(trace_store)`, and `DRD_(clean_memory)`.

## Control Flow
The declared instrumentation function is called by the Valgrind core for each translated basic block. The declared runtime helpers are called both from inserted dirty calls and from core memory tracking callbacks.

## Dependencies
It includes `libvex.h` for `IRSB` and `pub_tool_tooliface.h` for `VgCallbackClosure`. Other basic Valgrind types are available through those includes and surrounding DRD headers in implementation files.

## Integration Points
`drd_main.c` registers `DRD_(instrument)` and calls memory helpers for core events. `drd_clientreq.c` calls `DRD_(clean_memory)` for the public clean-memory request. `drd_load_store.c` implements the declared functions.

## Risks
The function signatures must match Valgrind's tool interface and dirty-call ABI. `VG_REGPARM(2)` on trace helpers is part of the helper calling convention and should not be changed casually.

## Test/Build Signals
Build compatibility with VEX and Valgrind tool interface headers is the primary signal. Runtime race tests validate that inserted helper calls reach these functions with correct address and size values.
