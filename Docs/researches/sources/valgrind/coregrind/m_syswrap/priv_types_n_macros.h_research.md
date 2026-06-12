# Research: sources/valgrind/coregrind/m_syswrap/priv_types_n_macros.h

## Purpose
This header defines the shared type and macro contract for Valgrind syscall wrappers. It standardizes syscall arguments, syscall status, table entries, wrapper declaration/definition macros, result-setting helpers, and PRE/POST memory/register tracking macros.

## Important APIs/Data Structures
`SyscallArgs` stores canonical syscall number, optional original syscall number for Darwin/FreeBSD, and up to eight arguments.

`SyscallStatus` tracks whether a syscall is complete, should be handed to the kernel, or idle, and carries the `SysRes` when complete.

`SyscallArgLayout` describes where syscall number and arguments live in guest state or guest stack for each supported platform.

`SyscallTableEntry` pairs a PRE wrapper and optional POST wrapper. `ML_(get_*_syscall_entry)` declarations expose OS-specific lookup functions.

Macros such as `DEFN_PRE_TEMPLATE`, `DEFN_POST_TEMPLATE`, `DECL_TEMPLATE`, `GENX_`, `GENXY`, `LINX_`, `LINXY`, `BSDX_`, and `BSDXY` generate consistent wrapper names and syscall table entries.

Status macros include `SET_STATUS_Success`, `SET_STATUS_Failure`, `SET_STATUS_from_SysRes`, `SUCCESS`, `FAILURE`, `RES`, `RESHI`, and `ERR`. Tracking macros include `PRE_REG_READ*`, `PRE_MEM_READ`, `PRE_MEM_WRITE`, `POST_MEM_WRITE`, and field helpers.

## Control Flow
The header has inline accessors but primarily expands code inside wrappers and syscall tables. PRE wrappers use argument macros and tracking macros to report register/memory reads. They set `SyscallStatus` to complete or leave it for kernel handoff. POST wrappers use `SUCCESS`/`FAILURE` and result accessors to report written memory.

## Dependencies
It includes `pub_core_basics.h` and assumes callers include options and signal headers where needed. It depends on OS/architecture macros, `VG_(tdict)` tool callbacks, `VG_TRACK`, `VG_(get_SP)`, `VG_(threads)`, endian macros, and `SysRes` constructors/accessors.

## Integration Points
Every `priv_syswrap-*.h` header and wrapper implementation uses this contract. Syscall table files rely on the wrapper-entry macros. Tool instrumentation receives argument and memory-access notifications through the tracking macros defined here.

## Risks
The macros hide control and data dependencies, so wrapper authors can accidentally use them outside the expected PRE/POST parameter names. `SyscallArgLayout` is platform-sensitive; wrong offsets produce incorrect undefined-value tracking. Endianness and stack/register argument handling are frequent sources of subtle tool false positives or missed errors.

## Test/Build Signals
Build signals include all wrapper definitions and syscall tables compiling across target OS/architecture combinations. Runtime signals include accurate undefined-value reports for syscall arguments, correct POST memory-write marking, FreeBSD second-result handling, Darwin/Solaris high-result access, and 64-bit argument merge behavior on 32-bit targets.
