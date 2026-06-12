# Research: sources/newlib-cygwin/winsup/cygwin/include/sys/cygwin.h

## Purpose

`sources/newlib-cygwin/winsup/cygwin/include/sys/cygwin.h` exposes Cygwin-specific public ABI hooks, version metadata, process information records, `cygwin_internal` request codes, and path/Win32 conversion functions.

## Important APIs/Data Structures

`per_process`, `per_process_cxx_malloc`, `external_pinfo`, `__cygwin_perfile`, `cygwin_getinfo_types`, `CW_*` request constants, mount flags such as `MOUNT_*`, `cygwin_internal`, `cygwin32_*_to_win32_path_list`, `cygwin_conv_path`, `cygwin_conv_path_list`, `cygwin_create_path`, `cygwin_winpid_to_pid`, `cygwin_logon_user`, `cygwin_set_impersonation_token`, and DLL attach/user-data declarations.

## Control Flow

There is no executable control flow in this header. Consumers include it to obtain constants, structure layouts, inline helpers, and function prototypes; runtime behavior is provided by the corresponding Cygwin runtime or delegated system headers.

## Dependencies

Direct include dependencies are `sys/types.h`, `limits.h`, `stdint.h`, `sys/resource.h`. The file also depends on stable Cygwin/newlib type definitions and any provider headers named by those includes.

## Integration Points

Installed under Cygwin include paths, this file is consumed by user programs, libc/newlib code, and Cygwin runtime sources that need the `cygwin.h` ABI.

## Risks

Changes can break source compatibility, binary structure layout, ioctl/request numbers, or macro values expected by portable Unix code. Guard macros and C++ linkage blocks must remain correct for mixed C/C++ consumers.

## Test/Build Signals

Build signals are successful preprocessing in C and C++ modes and compilation of consumers using the exported constants, structures, and prototypes from `cygwin.h`.
