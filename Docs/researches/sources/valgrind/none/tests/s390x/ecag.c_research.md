# Research: sources/valgrind/none/tests/s390x/ecag.c

## Purpose
`ecag.c` tests the Extract CPU Attribute instruction by querying cache topology and cache attribute values.

## Important APIs/Data Structures
The important helper is `ecag(int ai, int li, int ti)`, which places the attribute selector in register 3, executes `ECAG`, and returns register 2. `get_level_info` extracts one cache-level descriptor byte from the topology word.

## Control Flow
`main` first requests the cache topology summary. It loops over up to eight cache levels, skips absent caches, decodes type and scope fields, and then prints data/instruction line size, total size, and associativity using additional ECAG calls.

## Dependencies
It includes `opcodes.h` for the encoded `ECAG` macro, plus standard integer and formatting headers.

## Integration Points
As a standalone none-tool test, it checks that Valgrind can decode and emulate ECAG enough to expose stable cache-attribute output.

## Risks
The output is host/topology dependent, so expected files likely need filtering or architecture-specific baselines. The switch logic asserts if ECAG reports an impossible present-cache scope.

## Test/Build Signals
Successful execution prints `L<n>` topology and attribute lines for detected cache levels. Build requires the `ECAG` macro and s390x inline assembly support.
