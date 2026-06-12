# Research: sources/valgrind/coregrind/pub_core_translate.h

## Purpose
This header exposes the core interface to Valgrind's JIT translation wrapper around LibVEX. It lets the dispatcher/scheduler request translation of guest code and lets diagnostics print translation statistics.

## Important APIs/Data Structures
- `VG_(translate)(ThreadId tid, Addr orig_addr, Bool debugging_translation, Int debugging_verbosity, ULong bbs_done, Bool allow_redirection)` translates a basic block or superblock starting at `orig_addr` for a specific thread.
- `debugging_translation` and `debugging_verbosity` control diagnostic translation output.
- `bbs_done` provides a translation-count context to the implementation.
- `allow_redirection` controls whether redirection logic may alter the translated target.
- `VG_(print_translation_stats)()` emits translation statistics.

## Control Flow
When execution reaches guest code without a cached translation, core dispatch code calls `VG_(translate)`. The implementation is expected to invoke LibVEX, pass the result through tool instrumentation, install the generated code into the translation table, and return success/failure. Statistics can be printed during final reporting or debugging.

## Dependencies
The header includes `pub_core_basics.h` for `VG_`, `ThreadId`, `Addr`, `Bool`, `Int`, and `ULong`. The implementation depends on LibVEX, the tool interface, redirection, and translation-table modules, but those are intentionally hidden behind this small API.

## Integration Points
This API bridges dispatcher misses, redirection handling, tool instrumentation, and translation cache insertion. It pairs naturally with `pub_core_transtab.h`, which exposes cache lookup and insertion, and with `pub_core_tooliface.h`, which exposes `tool_instrument`.

## Risks
Incorrect `allow_redirection` use can translate the wrong entry point or bypass needed wrappers. Translation failure handling affects scheduler progress. Debugging flags are part of a diagnostic path, but excessive verbosity or incorrect counters can obscure translation-cache issues.

## Test/Build Signals
Build signals come from modules that call the translator. Runtime signals include successful execution of uncached guest code, translation statistics output, redirection tests, debug-translation options, and tool instrumentation tests that depend on translated IR being handed to the active tool.
