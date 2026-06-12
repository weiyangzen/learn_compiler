# Research: sources/newlib-cygwin/winsup/cygwin/hookapi.cc

## Purpose
Provides PE import-table inspection and import-address-table patching used by Cygwin to hook APIs, detect whether executables import `cygwin1.dll`, find missing direct DLL dependencies, reload LD_PRELOAD libraries, and repair hooks after fork.

## Important APIs/Data Structures
`function_hook` describes a function name, hook function, and original function. Helpers include `PEHeaderFromHModule`, `rvadelta`, `putmem`, `RedirectIAT`, `get_export`, `makename`, and `remap`. Public/internal APIs include `find_first_notloaded_dll`, `hook_or_detect_cygwin`, `hook_api`, `ld_preload`, and `fixup_hooks_after_fork`.

## Control Flow
The PE helpers validate DOS/NT headers, locate import/export directories, and map large executable import sections when needed. `hook_or_detect_cygwin` scans import descriptors for `cygwin1.dll`; in hook mode it redirects the target thunk and records the hook in `cygheap->hooks`, while detect mode returns a marker if Cygwin is imported. `hook_api` hooks a named import in an already loaded module. `ld_preload` loads colon-separated libraries from `LD_PRELOAD`, and `fixup_hooks_after_fork` reapplies recorded thunk writes.

## Dependencies
The file depends on Windows PE structures, `VirtualProtect`, `MapViewOfFile`, `CreateFileMapping`, `LoadLibraryEx`, `LoadLibraryW`, NT file open APIs, Cygwin `path_conv`, `cygheap` hook storage, and security attributes.

## Integration Points
TTY and process startup code can use `hook_api`/`hook_or_detect_cygwin` to patch imports or detect Cygwin programs. Fork child initialization calls `fixup_hooks_after_fork`. `find_first_notloaded_dll` supports diagnostics for failed executable loading.

## Risks
IAT patching is architecture- and memory-protection-sensitive. Large executable remapping must include both import descriptors and string tables without mapping too much virtual memory. Hook name variants (`_name64`, `_name32`) must match exports/imports. Direct dependency detection intentionally does not resolve indirect dependencies or exact Windows DLL search order.

## Test/Build Signals
Tests should cover Cygwin import detection, hooking a known imported function, fork after hooks, large executable import tables, missing direct DLL reporting, and `LD_PRELOAD` success/failure. Build signals include PE type availability and current-architecture thunk size correctness.
