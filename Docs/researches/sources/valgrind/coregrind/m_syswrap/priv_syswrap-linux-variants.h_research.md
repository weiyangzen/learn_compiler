# Research: sources/valgrind/coregrind/m_syswrap/priv_syswrap-linux-variants.h

## Purpose
This small header declares hooks for Linux variant-specific syscall behavior, currently focused on BProc-related handling. It separates variant policy from the main Linux syscall wrapper declarations.

## Important APIs/Data Structures
`ML_(linux_variant_PRE_sys_bproc)(UW, UW, UW, UW, UW, UW)` returns `0` to let the syscall proceed to the kernel or a nonzero error value to fail it. `ML_(linux_variant_POST_sys_bproc)(UW, UW, UW, UW, UW, UW)` runs after a BProc syscall.

Temporary aliases `TId`, `UW`, and `SR` shorten common Valgrind types, though only `UW` is used in these declarations.

## Control Flow
There is no executable flow here. Linux wrapper code can call the PRE helper before handing BProc operations to the kernel and the POST helper after kernel completion.

## Dependencies
It includes `pub_core_basics.h` for `ThreadId` and assumes `UWord`/`SysRes` are available through the core basics environment. It is Linux-specific and should only be used by Linux wrapper implementations that know the variant syscall contract.

## Integration Points
The file integrates Linux syscall wrappers with optional variant support without polluting the general Linux wrapper catalog. It can be included by Linux syscall table or wrapper code that handles multiplexed or variant-only syscall numbers.

## Risks
The PRE helper's return convention is easy to misuse because nonzero means fail with that value, not success. BProc is variant-specific, so unconditional use on nonmatching Linux environments would create false failures or unhandled calls.

## Test/Build Signals
Build signals are resolution of both `ML_(linux_variant_*)` symbols where BProc support is enabled. Runtime signals should cover PRE returning `0`, PRE returning an error, and POST observation after a kernel-handled call.
