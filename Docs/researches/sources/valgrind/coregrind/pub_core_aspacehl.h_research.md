# Research: sources/valgrind/coregrind/pub_core_aspacehl.h

## Purpose
Exposes higher-level address-space services that sit above `m_aspacemgr` because they may use dynamic allocation or other services disallowed in the low-level manager.

## Important APIs/Data Structures
No core-only declarations are added. The exported API is supplied by `pub_tool_aspacehl.h`.

## Control Flow
This header only routes includes. Runtime behavior belongs to the high-level address-space implementation and the tool-visible declarations.

## Dependencies
Depends on `pub_tool_aspacehl.h`.

## Integration Points
Core and tools can share high-level address-space helper contracts while keeping the low-level address-space manager nearly standalone.

## Risks
Layering matters: functions reachable through this header may rely on allocation, so they should not be pulled into the low-level `m_aspacemgr` dependency core.

## Test/Build Signals
Compile coverage confirms the include wrapper remains valid. Address-space tests should validate the underlying helpers against mapping, protection, and ownership cases.
