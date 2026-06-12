# Research: sources/valgrind/none/nl_main.c

## Purpose
Implements Nulgrind, the minimal Valgrind tool. It performs no client instrumentation or analysis and primarily exercises the core tool interface.

## Important APIs/Data Structures
Uses Valgrind public tool headers and callbacks: `nl_pre_clo_init`, `nl_post_clo_init`, `nl_instrument`, `nl_fini`, `VG_(details_*)`, `VG_(basic_tool_funcs)`, `VG_(needs_xml_output)`, `VG_(needs_core_errors)`, and `VG_DETERMINE_INTERFACE_VERSION`.

## Control Flow
At load time `nl_pre_clo_init` registers tool metadata, average translation size, callbacks, XML support, and core-error support. After command-line option parsing, `nl_post_clo_init` disables core error handling unless file-descriptor tracking is active. During execution, `nl_instrument` returns each VEX basic block unchanged. `nl_fini` does nothing.

## Dependencies
Depends on Valgrind's public tool interface, VEX IR types, core option state such as `VG_(clo_track_fds)`, and the Valgrind tool loader.

## Integration Points
Nulgrind is built by `none/Makefile.am` and participates in regression tests that verify Valgrind core behavior without tool-specific instrumentation effects.

## Risks
Because it returns basic blocks unchanged, any unexpected behavior usually points to Valgrind core, VEX, or scheduler paths. The delayed disabling of core errors is tied to file descriptor tracking semantics and can affect expected stderr output.

## Test/Build Signals
Successful build confirms tool-interface compatibility. Runtime tests should show normal program execution under `--tool=none`; fd-tracking tests can still produce core errors when enabled.
