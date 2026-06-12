# Research: sources/valgrind/include/pub_tool_clreq.h

## Purpose

`pub_tool_clreq.h` is the public tool header for Valgrind client requests. In this snapshot it is a thin forwarding header that exposes the client-request definitions from `valgrind.h`.

## Important APIs and Data Structures

The header defines no new types or functions of its own. Its API surface is whatever `valgrind.h` provides, including client request macros, request numbers, and helper forms used by tools and instrumented client code.

## Control Flow

There is no local control flow. Inclusion of this file causes the compiler to process `valgrind.h`, after which tool code can use the client request macros. Actual handling occurs through callbacks registered via the tool interface, not in this header.

## Dependencies

It depends directly on `valgrind.h`. This is a tool-facing convenience dependency and avoids requiring users of the public tool API to know the exact lower-level request header.

## Integration Points

The header integrates with `pub_tool_tooliface.h` through `VG_(needs_client_requests)`, where a tool registers a request handler. It also bridges tools with client code compiled against Valgrind request macros.

## Risks

The main risk is that this file looks empty while actually importing a broad external request namespace. Changes in `valgrind.h` can affect users of this header without local edits here. Build environments must ensure the generated or configured `valgrind.h` is available.

## Test and Build Signals

Build signals are successful compilation of tools that include `pub_tool_clreq.h` and client-request smoke tests that issue a request and reach the registered handler. Header dependency failures will appear as missing `valgrind.h` or missing request macro definitions.
