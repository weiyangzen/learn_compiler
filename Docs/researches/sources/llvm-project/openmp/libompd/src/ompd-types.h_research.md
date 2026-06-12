# Research: sources/llvm-project/openmp/libompd/src/ompd-types.h

## Purpose
This header provides OMPD type-version and constant definitions that supplement `omp-tools.h` for the libompd implementation and debugger clients.

## Important APIs/Data Structures
- `OMPD_TYPES_VERSION` records the type-header version as `20180906`.
- Thread-id kind constants identify pthread, LWP, Windows thread, and implementation-defined ranges.
- `OMPD_SEGMENT_UNSPECIFIED` represents an unspecified memory segment in `ompd_address_t` values.
- Device constants identify host address spaces and implementation-defined device ranges.

## Control Flow
The file contains only declarations and macros. It wraps inclusion of `omp-tools.h` in `extern "C"` so C++ implementation files can use C ABI declarations cleanly.

## Dependencies
It depends directly on `omp-tools.h` for typedefs such as `ompd_thread_id_t`, `ompd_seg_t`, and `ompd_device_t`.

## Integration Points
`omp-debug.h` includes this header before defining libompd handle structs. OMPD implementations compare device kind against `OMPD_DEVICE_KIND_HOST` and initialize addresses with `OMPD_SEGMENT_UNSPECIFIED`.

## Risks
The constants are ABI-facing: changing numeric values would break debugger/runtime agreement. The header assumes C++ compilation because it uses unconditional `extern "C"`; pure C inclusion would fail unless guarded by a C++ compiler context.

## Test/Build Signals
Build coverage appears across all libompd C++ sources that include `omp-debug.h`. Runtime coverage is indirect through host-only API tests that check stale handles, device support, and target address handling.
