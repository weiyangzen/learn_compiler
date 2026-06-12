# Research: sources/llvm-project/offload/liboffload/API/Memory.td

## Purpose
This TableGen file defines liboffload memory allocation, free, metadata query, copy, fill, host registration, and unregistration APIs.

## Important APIs and Data Structures
It defines `ol_alloc_type_t`, memory register flag typedef/enum, functions `olMemAlloc`, `olMemFree`, typed enum `ol_mem_info_t`, `olGetMemInfo`, `olGetMemInfoSize`, `olMemcpy`, `olMemFill`, `olMemRegister`, and `olMemUnregister`.

## Control Flow
Allocation creates host/device/managed memory and returns a pointer from a shared virtual address range. Metadata queries accept any pointer inside a liboffload allocation. Copies and fills may be synchronous without a queue or queued asynchronously. Registration pins or registers host ranges and returns a stable device-accessible pointer; unregistration may unlock depending on flags and remaining users.

## Dependencies
It depends on device and queue handles, common result/error definitions, and TableGen type-tagged parameter support.

## Integration Points
Memory APIs provide storage for program data and kernel arguments used by kernel and program APIs. Registered host memory integrates with backend transfer paths.

## Risks
Partial overlap of registered ranges is explicitly disallowed and must be enforced by implementation. Fill requires `FillSize` to be a multiple of `PatternSize`, but zero pattern size should also be considered by implementation. Documentation says `olGetMemInfoSize` returns queue query size, likely a copy/paste wording issue.

## Test and Build Signals
Allocation/free, invalid size, info query, host/device memcpy, fill pattern, registration overlap, lock/unlock flag, and not-found tests validate this API.
