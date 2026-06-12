# Research: sources/newlib-cygwin/winsup/utils/mingw/bloda.cc

## Purpose

`mingw/bloda.cc` implements the "Big List of Dodgy Apps" detector used by `cygcheck`. It scans the host for known applications or drivers that historically interfered with Cygwin, then reports potential conflicts.

## Important APIs and Data Structures

`enum bad_app` identifies known application families. `bad_app_info` stores the application ID, display text, and a bitmask of detection methods found. `bad_app_det_method` enumerates detection types: HKLM registry key, HKCU registry key, filename, process name, and loaded hook DLL or driver. `bad_app_det` maps one detection rule to one bad-app ID.

System snapshots are represented by `PSYSTEM_PROCESS_INFORMATION` from `NtQuerySystemInformation(SystemProcessInformation)` and by `system_module_list`, which stores device-driver base addresses and names returned by PSAPI.

## Control Flow

`dump_dodgy_apps` is the external entry point called by `cygcheck`. It gathers the current process list and loaded driver/module list, clears all found flags, runs each rule in `dodgy_app_detects[]` through `detect_dodgy_app`, marks the corresponding `bad_app_info`, and prints a summary when any detection succeeds.

`detect_dodgy_app` dispatches by rule type. Registry checks call `RegOpenKeyEx`. File checks expand `%env%` components with `expand_path` and probe with `CreateFile`. Process checks convert the configured ASCII process name to a `UNICODE_STRING` and scan the process snapshot. Hook-DLL checks scan loaded driver/module names.

## Dependencies

The file is MinGW-oriented and includes Windows, PSAPI, native NT status, and `winternl` headers while intentionally masking Cygwin's `cygwin_internal` macro. It links through the MinGW Makefile with PSAPI and `ntdll`.

## Integration Points

`dump_dodgy_apps(int verbose)` is consumed by `cygcheck.cc` or its system-info dump path. In verbose mode it reports which detection method matched; in non-verbose mode it prints only the application description.

## Risks

The detection list is hard-coded and may become stale. `get_module_list` appears to allocate `modlist->name[0]` inside the loop instead of `modlist->name[i]`, which would corrupt module-name storage and weaken hook-DLL detection. Registry and file checks can be affected by permissions, 32-bit versus 64-bit registry views, and environment expansion. Process and driver snapshots race with system activity.

## Test and Build Signals

Build validation requires MinGW headers and linking against `psapi` and `ntdll`. Tests should isolate `expand_path`, registry-key detection, file detection with temporary paths, process-name matching, module-name matching, verbose output formatting, and no-detection silence. Static review should specifically check the module-name allocation loop.
