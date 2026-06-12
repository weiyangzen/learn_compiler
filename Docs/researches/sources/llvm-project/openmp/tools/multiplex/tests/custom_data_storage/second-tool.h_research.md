# Research: sources/llvm-project/openmp/tools/multiplex/tests/custom_data_storage/second-tool.h

## Purpose
This header defines the nested OMPT tool for the custom data storage test. It is intentionally small: it embeds the multiplexer again and then includes callback-printing handlers with a `second_tool` prefix.

## Important APIs/data structures
The only local configuration is `CLIENT_TOOL_LIBRARIES_VAR "PRINT_EMBEDDED_TOOL_LIBRARIES"`. It includes `ompt-multiplex.h`, then defines `_TOOL_PREFIX " second_tool:"` for `callback.h`.

## Control flow
When this nested tool's `ompt_start_tool` is resolved, `ompt-multiplex.h` first tries to load any further embedded tool from `PRINT_EMBEDDED_TOOL_LIBRARIES`. The callback helper's start routine is then renamed and invoked as this tool's own implementation. In the tested path no third tool is required, so this header behaves as a callback-printing OMPT tool behind the first multiplexer.

## Dependencies
It depends on the multiplex header and `callback.h`, with OMPT declarations coming through those includes. Runtime behavior depends on environment variables and dynamic loading support.

## Integration points
This is loaded by the first tool through `CUSTOM_DATA_STORAGE_TOOL_LIBRARIES`. It receives client-side data pointers provided by the first tool's custom accessor functions.

## Risks
Because it also includes the multiplex header, accidental `PRINT_EMBEDDED_TOOL_LIBRARIES` settings can create an additional nested load path. Its correctness in the custom data storage test depends on the owning first tool returning valid client data slots.

## Test/build signals
The custom data storage FileCheck patterns expect `second_tool` callback output for thread begin/end, implicit tasks, parallel begin/end, task creation/scheduling, barriers, control-tool ancestry, and shutdown.
