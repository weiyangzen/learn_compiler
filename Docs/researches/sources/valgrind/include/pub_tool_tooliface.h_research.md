# Research: sources/valgrind/include/pub_tool_tooliface.h

## Purpose

`pub_tool_tooliface.h` defines the core/tool registration interface. A Valgrind tool uses it to provide initialization, instrumentation, finalization, details metadata, optional capabilities, replacement malloc hooks, and event tracking callbacks.

## Important APIs and Data Structures

`VG_(tl_pre_clo_init)` is the tool pre-command-line initialization entry point, normally defined by `VG_DETERMINE_INTERFACE_VERSION`. `VgCallbackClosure` carries non-redirected address, redirected address, and requesting `ThreadId` into the instrumentation callback. `VG_(basic_tool_funcs)` registers `post_clo_init`, the VEX IR instrumentation function, and `fini`. Detail setters include `VG_(details_name)`, version, description, copyright, average translation size, and bug-report address. Capability registration includes `VG_(needs_libc_freeres)`, `VG_(needs_cxx_freeres)`, `VG_(needs_core_errors)`, `VG_(needs_tool_errors)`, `VG_(needs_superblock_discards)`, command-line options, client requests, syscall wrappers, sanity checks, stats printing, location info, var info, malloc replacement, XML output, and final IR tidy pass. `CorePart` identifies core event sources. Many `VG_(track_*)` APIs register callbacks for memory mappings, stack changes, register/memory accesses, scheduler events, thread lifecycle, and signal delivery.

## Control Flow

A tool defines `tl_pre_clo_init`, fills detail metadata, registers required basic functions, then optionally declares needs before command-line processing and execution. During translation, the core calls the registered instrumenter with an incoming `IRSB`, layout, extents, host arch info, and word types. During execution, registered tracking callbacks fire from core events or generated instrumentation. At exit, `fini` runs with the client exit code.

## Dependencies

It includes `pub_tool_errormgr.h` and `libvex.h`. It depends on VEX IR structures, error/suppression callbacks, malloc replacement support, core scheduler events, and translation-table discard machinery.

## Integration Points

This is the main integration point for all Valgrind tools. It connects VEX translation, redirection-aware code addresses, command-line parsing, error reporting, client requests, syscall observation, heap replacement, XML output, memory/register shadowing, thread events, and signal handling.

## Risks

Instrumentation must be deterministic for the same input block because blocks can be retranslated. Tools must distinguish `nraddr` from `readdr` when associating metadata with code addresses. IR preambles before the first `IMark` should be copied verbatim. If a tool registers a capability, required callbacks must be valid and obey ownership contracts, such as freeing pre-syscall allocation state in post-syscall callbacks. Stack specialized callbacks have calling-convention requirements.

## Test and Build Signals

Signals include building a minimal tool, instrumentation golden tests over VEX IR, redirected malloc/wrapper scenarios, superblock discard tests, client request handling, syscall pre/post callbacks, malloc replacement tests, stack/register/memory tracking tests, thread lifecycle tests, signal delivery callbacks, and XML-output mode tests.
