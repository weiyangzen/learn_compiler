# Research: sources/valgrind/coregrind/pub_core_tooliface.h

## Purpose
This header defines the core side of Valgrind's tool interface. It stores the selected tool's details, declared needs, callable callbacks, and event-tracking hooks used by the core to delegate instrumentation, error handling, memory notifications, syscall wrapping, and finalization to a tool.

## Important APIs/Data Structures
- `VG_TDICT_CALL(fn, args...)` asserts that a required callback is present before calling through `VG_(tdict)`.
- `VG_TRACK(fn, args...)` conditionally calls optional tracking hooks.
- `VgDetails` stores tool metadata: name, version, description, copyright/author, bug reporting address, and average translation size.
- `VgNeeds` captures feature requests such as freeres handling, core/tool errors, command-line options, client requests, syscall wrappers, sanity checks, malloc replacement, XML output, and a final IR tidy pass.
- `VgToolInterface` is the main callback table. It contains mandatory lifecycle/instrumentation callbacks, optional error/suppression APIs, command-line parsing hooks, syscall hooks, malloc replacement hooks, memory/register/thread/signal tracking hooks, and fast stack tracking variants.
- Globals: `VG_(details)`, `VG_(needs)`, and `VG_(tdict)`.
- `VG_(finish_needs_init)` validates and completes tool-needs initialization.

## Control Flow
A tool initializes its details, needs, and callback table during early startup. The core later routes events through `VG_TDICT_CALL` for required behavior and `VG_TRACK` for optional notifications. The `needs` bits decide which callback groups are meaningful and which core paths should invoke tool-specific behavior.

## Dependencies
The interface includes `pub_tool_tooliface.h` for shared tool-facing types such as `IRSB`, `VgCallbackClosure`, `Error`, `Supp`, `SysRes`, and tool setup declarations. Many callback signatures also rely indirectly on VEX IR and core/tool type definitions from the public Valgrind headers.

## Integration Points
`m_tooliface.c` is the natural implementation point for initialization and validation. Translation code calls `tool_instrument` and optionally `tool_final_IR_tidy_pass`; error manager paths call error/suppression callbacks; syscall wrappers call pre/post syscall hooks; memory and stack management paths emit `VG_TRACK` notifications; replacement malloc dispatch calls the malloc callbacks when requested.

## Risks
The callback table is binary-sensitive inside the core even though tools are insulated through setter functions. A missing required callback trips `VG_TDICT_CALL`; a mismatched `needs` bit can leave hooks unset or unnecessarily active. Stack tracking has multiple fixed-size fast paths and aggregate booleans, so initialization must keep the flags consistent with installed hooks.

## Test/Build Signals
Builds of every Valgrind tool exercise this header. Runtime signals include startup failures from `VG_(finish_needs_init)`, assertions from `VG_TDICT_CALL`, tool option parsing tests, malloc replacement tests, syscall wrapper tests, and memory/register tracking behavior in tools such as Memcheck, Helgrind, and DHAT.
