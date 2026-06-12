# Research: sources/valgrind/coregrind/pub_core_vki.h

## Purpose
This header is the core-facing top-level include for Valgrind kernel-interface declarations. It re-exports tool-visible VKI definitions and adds one core startup consistency-check hook for fragile kernel ABI structures.

## Important APIs/Data Structures
- Includes `pub_tool_vki.h`, which provides kernel ABI types visible to both core and tools.
- Includes `pub_core_basics.h` for core naming/types.
- Declares `VG_(vki_do_initial_consistency_checks)(void)`, which validates signal-related VKI definitions at startup.

## Control Flow
Core modules include this header when they need kernel ABI types. During initialization, the core calls the consistency-check routine to ensure types such as `vki_sigset_t` and signal action conversion layouts match expectations before signal handling begins.

## Dependencies
The file depends directly on `pub_tool_vki.h` and `pub_core_basics.h`. Actual platform VKI definitions come indirectly from the include/vki hierarchy selected by build configuration.

## Integration Points
Signal handling, syscall wrappers, thread state, and platform code consume VKI types through this header. The consistency-check function integrates with startup checks before Valgrind starts running client code.

## Risks
The header deliberately exposes kernel declarations to tools, a known layering compromise. Kernel ABI drift or incorrect platform definitions can break signal delivery and syscall marshalling. If startup checks are skipped or incomplete, failures may appear later as hard-to-diagnose signal corruption.

## Test/Build Signals
Build coverage across supported OS/architecture combinations validates include selection. Runtime signals include startup consistency-check failures and signal action/mask behavior in signal-heavy tests.
