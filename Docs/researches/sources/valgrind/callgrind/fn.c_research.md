# Research: sources/valgrind/callgrind/fn.c

## Purpose
This module maps instruction addresses to object, file, and function nodes, tracks active recursion counts by function, and applies function-specific configuration.

## Important APIs/Data Structures
It maintains `obj_table`, `current_fn_active`, runtime resolver pattern arrays, and optional `_exit` rename state. Public APIs include `CLG_(init_obj_table)`, `CLG_(get_obj_node)`, `CLG_(get_file_node)`, `CLG_(get_debug_info)`, `CLG_(get_fn_node)`, `CLG_(get_fn_entry)`, `CLG_(init_fn_array)`, `CLG_(copy_current_fn_array)`, `CLG_(get_current_fn_array)`, and `CLG_(set_current_fn_array)`.

## Control Flow
The module hashes objects by debug-info filename, files by path, and functions by name. `CLG_(get_fn_node)` obtains debug info for a BB, synthesizes names for unknown addresses, detects function entries, handles runtime-resolve and `_exit` special cases, creates or finds nodes, initializes first-seen function attributes, and applies command-line pattern configuration.

## Dependencies
It depends on `global.h`, Valgrind debug-info APIs, `CLG_(get_cxt)`, `CLG_(update_fn_config)`, and command-line defaults in `CLG_(clo)`.

## Integration Points
`bb.c` attaches `fn_node`s to BBs. `context.c` and `callstack.c` use function nodes for contexts and active recursion depth. Dump output uses object/file/function node numbers for compressed profile output.

## Risks
Runtime resolver byte-pattern matching is architecture-specific and fragile. Missing debug info falls back to synthetic names, which affects call tree readability. Active function array resizing must keep pace with `distinct_fns`.

## Test/Build Signals
Profiles with correct function/file/object names, PLT skipping, malloc/realloc/free tagging, and runtime resolver handling validate this module.
