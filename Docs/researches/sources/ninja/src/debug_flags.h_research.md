# Research: sources/ninja/src/debug_flags.h

## Purpose

`debug_flags.h` declares process-wide debug and behavior flags shared across Ninja modules.

## Important APIs and Data Structures

- Extern globals: `g_explaining`, `g_keep_depfile`, `g_keep_rsp`, and `g_experimental_statcache`.
- Forward declarations for `Edge` and `Node` are present for related debug interfaces, though no functions are declared here.

## Control Flow

The header has no control flow. It exposes global flags for other translation units to check or modify.

## Dependencies

The header includes `stdio.h` and forward-declares graph types. The storage is provided by `debug_flags.cc`.

## Integration Points

Modules that explain rebuild decisions, decide whether to delete depfiles/rspfiles, or use stat-cache behavior include this header to consult global settings.

## Risks

Global flags can introduce hidden dependencies between tests and runtime modes if not reset. Because this header exposes mutable externs directly, any include site can change process-wide behavior.

## Test and Build Signals

Compile and link success across all flag consumers is the basic signal. Behavioral signals come from tests or tools that toggle explain mode, depfile/rspfile retention, and stat-cache selection.
