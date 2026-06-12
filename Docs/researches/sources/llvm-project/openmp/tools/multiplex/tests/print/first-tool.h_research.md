# Research: sources/llvm-project/openmp/tools/multiplex/tests/print/first-tool.h

## Purpose
This header defines the first OMPT tool for the basic print multiplex test. It enables default data-pair multiplexing and prints callbacks under a first-tool prefix.

## Important APIs/data structures
It defines `CLIENT_TOOL_LIBRARIES_VAR "PRINT_TOOL_LIBRARIES"`, includes `ompt-multiplex.h`, sets `_TOOL_PREFIX " _first_tool:"`, and includes `callback.h`.

## Control flow
The included multiplexer renames the callback helper's `ompt_start_tool`, loads the nested tool named by `PRINT_TOOL_LIBRARIES`, and supplies own/client OMPT lookup shims. The callback helper then registers its print callbacks as the owning tool.

## Dependencies
It depends on the multiplex header and the callback-printing helper header. It relies on the default `ompt_multiplex_data_pair_t` path because it does not define custom data access macros.

## Integration points
This shared library is loaded through `OMP_TOOL_LIBRARIES` in `print.c`. It becomes the outer tool that forwards OMPT events to the nested second tool.

## Risks
The header is intentionally order-sensitive: `ompt-multiplex.h` must be included before `callback.h` so the callback helper's `ompt_start_tool` is renamed. Any change to `CLIENT_TOOL_LIBRARIES_VAR` must stay aligned with the test RUN environment.

## Test/build signals
`print.c` checks for `_first_tool` callback output and verifies that the default multiplexer assigns distinct own-tool OMPT data values.
