# Research: sources/llvm-project/openmp/tools/multiplex/tests/print/second-tool.h

## Purpose
This header defines the nested callback-printing OMPT tool used by the basic print multiplex test.

## Important APIs/data structures
It defines `CLIENT_TOOL_LIBRARIES_VAR "PRINT_EMBEDDED_TOOL_LIBRARIES"`, includes `ompt-multiplex.h`, sets `_TOOL_PREFIX " second_tool:"`, and includes `callback.h`.

## Control flow
The multiplexer start function may attempt to load a further embedded tool, then invokes the renamed callback helper start function for this tool. In the normal test configuration this is the innermost active tool and simply registers print callbacks.

## Dependencies
It depends on `ompt-multiplex.h`, `callback.h`, dynamic loading support, and OMPT runtime interfaces supplied by the outer tool's client lookup shim.

## Integration points
The first tool loads this tool through `PRINT_TOOL_LIBRARIES`. It receives client-side `ompt_data_t` pointers from the outer multiplexer and prints events with the `second_tool` prefix.

## Risks
An unexpected `PRINT_EMBEDDED_TOOL_LIBRARIES` environment setting can add another nested tool and alter behavior. The header also inherits all ordering constraints from including `ompt-multiplex.h` before `callback.h`.

## Test/build signals
`print.c` validates `second_tool` output for the same lifecycle, task, parallel, barrier, and control-tool events as the first tool.
