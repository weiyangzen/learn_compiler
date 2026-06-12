# Research: sources/llvm-project/openmp/libompd/gdb-plugin/ompdAPITests.c

## Purpose

This C file implements Python-callable test routines for the OMPD tool interface. The routines are exported through prototypes and method bindings in `ompdModule.c`, then invoked from the GDB command `ompdtestapi <api name>` in `ompd.py`. The tests call real OMPD APIs with valid, invalid, null, and boundary inputs and print whether expected return codes were observed.

## Important APIs/Data Structures

- Local context structs `_ompd_aspace_cont` and `_ompd_thread_cont`, plus `context` and `invalidcontext` fixtures.
- Declared callback functions `_alloc`, `_free`, `_sizes`, `_sym_addr`, `_read`, `_read_string`, `_endianess`, `_thread_context`, and `_print` match the extension/backend callback surface.
- Test functions include coverage for initialization/version APIs, address-space APIs, thread/parallel/task handle APIs, compare/release APIs, state/frame/function queries, display control variables, ICV enumeration and lookup, tool data, and state enumeration.
- The tests accept Python `PyObject *args`, extract capsules such as `"AddressSpace"`, `"ThreadHandle"`, `"ParallelHandle"`, and `"TaskHandle"`, call OMPD C APIs, and print textual pass/fail messages.

## Control Flow

Each `test_ompd_*` function begins by extracting any required handle capsule or id argument from Python. It performs a primary "correct arguments" call, handles expected unavailable or stale cases for contexts where the target is not in an OpenMP region, then runs negative checks such as unsupported thread kind, invalid thread number, wrong size, null output pointer, or null handle. Most functions return `Py_None` after printing diagnostics rather than raising Python exceptions.

## Dependencies

- Python C API for tuple extraction and returning `Py_None`.
- OMPD declarations from `omp-tools.h`.
- Runtime-loaded OMPD functions resolved by weak forwarding definitions in `ompdModule.c`.
- `dlfcn`, `pthread`, and C library headers for the same environment as the plugin extension.

## Integration Points

`ompd.py` command `ompdtestapi` prepares current address-space, thread, parallel, or task handles and calls these functions through `ompdModule`. `ompdModule.c` declares these test function prototypes and adds them to its Python method table. The test code validates the OMPD implementation in `omp-debug.cpp` through the same dynamic-link and callback path used by normal plugin commands.

## Risks

- Many tests assume specific target program shapes and breakpoint locations documented in comments; running them in a different context can produce expected unavailable/stale results or misleading failures.
- The tests print outcomes rather than returning structured assertions, so automation must parse stdout.
- Some release-handle tests are disabled or noted as questionable because handles originate from Python capsules with destructors.
- Negative tests allow multiple acceptable error codes in places, which is pragmatic for runtime contexts but weakens strict conformance checking.
- Capsule extraction is generally not checked for failure before dereferencing.

## Test/Build Signals

The file itself is the test body for `ompdtestapi`. Expected signals are lines such as `Testing "ompd_get_thread_handle"...`, `Test: With Correct Arguments.`, `Success.`, or `Failed, with return code = ...`. It is built as part of the GDB plugin extension when included by that build, not by the `libompd/src/CMakeLists.txt` target.
