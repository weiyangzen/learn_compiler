# Research: sources/newlib-cygwin/winsup/cygwin/include/cygwin/core_dump.h

## Purpose
Defines the Win32 note payload structures embedded in Cygwin core dumps for process, thread, module, and process-status records.

## Important APIs/Data Structures
Important declarations include functions none declared; structs `win32_core_process_info`, `win32_core_thread_info`, `win32_core_module_info`, `win32_pstatus`; typedefs `win32_pstatus_t`; and macros/constants `NOTE_INFO_PROCESS`, `NOTE_INFO_THREAD`, `NOTE_INFO_MODULE`, `NOTE_INFO_MODULE64`. The header role is Cygwin-private public ABI include, ABI data-layout provider.

## Control Flow
At compile time, the include path enters through the `_CYGWIN_CORE_DUMP_H` guard; then imports `windows.h` before exposing local declarations; conditional blocks gate declarations on `_CYGWIN_CORE_DUMP_H`, `__GNUC__`; there is no runtime control flow in the header; its effect is compile-time constant, type, and layout selection.

## Dependencies
direct includes: `windows.h`; Cygwin runtime headers and Newlib type definitions; Windows API types from `windows.h`.

## Integration Points
Integrates process, terminal, login-accounting, signal, debugger, and wait-status consumers with Cygwin's Unix-on-Windows ABI.

## Risks
structure and typedef changes can break ABI or binary compatibility; macro value changes can silently alter caller behavior or wire-format interpretation; feature-test or architecture guards can expose different APIs across builds; machine-context layouts must stay aligned with debugger and Windows context assumptions.

## Test/Build Signals
compile a translation unit that includes this header under C and C++ modes when linkage guards are present; check `sizeof`, alignment, and field-offset expectations for exported structures on supported architectures; preprocessor tests should confirm important constants remain available with expected values.
