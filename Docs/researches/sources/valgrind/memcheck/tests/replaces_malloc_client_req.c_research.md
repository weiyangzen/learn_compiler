# Research: sources/valgrind/memcheck/tests/replaces_malloc_client_req.c

## Purpose

`replaces_malloc_client_req.c` validates client requests that report whether the current Valgrind tool replaces malloc and what tool name is active.

## Important APIs and Data Structures

The file uses `VALGRIND_REPLACES_MALLOC`, `VALGRIND_GET_TOOLNAME`, fixed-size buffers `buf[100]` and `small_buf[5]`, and query calls with null or zero-length buffers.

## Control Flow

`main` prints the malloc-replacement flag, queries the tool name into a normal buffer, queries the length with a null buffer, queries into a deliberately small buffer to observe truncation handling, then exercises bad cases with zero length and null buffer combinations.

## Dependencies

It depends on `../memcheck.h` and `stdio.h`. The client request results differ between native execution and execution under a Valgrind tool.

## Integration Points

The file integrates with Valgrind client-request dispatch and Memcheck's advertised malloc replacement status.

## Risks

Expected output must distinguish native runs from Valgrind runs. Small-buffer handling must avoid assuming full tool names fit in the destination.

## Test and Build Signals

Expected signals under Memcheck include a true malloc-replacement flag, tool name `memcheck` with its actual length, correct truncation reporting, and no crash for the bad-query cases.
