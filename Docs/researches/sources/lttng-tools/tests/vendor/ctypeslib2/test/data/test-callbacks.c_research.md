# Research: sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-callbacks.c

Source group: `group-007351-6227c6848fc7`
Grouped report: `Docs/researches/groups/group-007351-6227c6848fc7_research.md`

## `sources/lttng-tools/tests/vendor/ctypeslib2/test/data/test-callbacks.c`
Purpose: fixture for function-pointer and callback support. It exports `twice`, a global function pointer `ptwice`, a function returning a function pointer, a typedef’d callback type `func_type`, a callback invoker `call_func`, and a struct with callback fields consumed by `call_cbs`.

Integration: used by codegen tests plus the shared-library build step in `test.sh`. Important ABI surface is function pointer typedefs, fields, and call signatures.
