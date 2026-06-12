# Research: sources/llvm-project/offload/include/OpenMP/OMPT/Connector.h

## Purpose
This header defines the dynamic-library connector used to establish OMPT communication between OpenMP runtime layers.

## Important APIs and Data Structures
It defines `OmptConnectRtnTy` and `OmptLibraryConnectorTy`. The connector stores a library identifier, an initialization flag, and a function pointer to the discovered `ompt_<lib>_connect` routine.

## Control Flow
`connect()` lazily calls `initialize()`, which attempts to load `<LibIdent>.so` as a permanent LLVM dynamic library and find `ompt_<LibIdent>_connect`. If found, `connect()` passes an `ompt_start_tool_result_t` to that routine.

## Dependencies
It depends on `llvm/Support/DynamicLibrary.h`, `omp-tools.h`, `omptarget.h`, `Shared/Debug.h`, and `OMPT_SUPPORT`.

## Integration Points
Constructors for libomptarget or plugins can create connector instances early, before normal runtime entry points, so OMPT availability is known at library load time.

## Risks
The implementation constructs a `.so` name directly, so platform differences and install names matter. Failure to load simply leaves a null connection handle, so missing instrumentation can be quiet except for debug logs.

## Test and Build Signals
OMPT integration tests and debug output under `ODT_Tool` show whether libraries and connect symbols were discovered.
