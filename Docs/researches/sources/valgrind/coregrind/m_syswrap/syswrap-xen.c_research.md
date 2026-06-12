# Research: sources/valgrind/coregrind/m_syswrap/syswrap-xen.c

## Purpose

`syswrap-xen.c` implements Valgrind core syscall-wrapper support for Xen hypercalls when `ENABLE_XEN` is defined. It maps Xen hypercall numbers to pre/post handlers, validates and marks guest memory accessed by those hypercalls, reports unsupported interface versions or suboperations, and returns `ENOSYS`/`EINVAL` style failures for cases the wrapper cannot model.

## Important APIs/Data Structures

- `PRE(name)` and `POST(name)` expand to Xen-specific syscall wrapper templates for each supported hypercall family.
- `bad_intf_version`, `bad_subop`, and `bad_before` emit diagnostic warnings, optional stack traces, and fail the wrapper status for unsupported cases.
- The pre handlers cover hypercall families including `memory_op`, `mmuext_op`, `xsm_op`, `sched_op`, `evtchn_op`, `evtchn_op_compat`, `physdev_op`, `xen_version`, `grant_table_op`, `sysctl`, `domctl`, `hvm_op`, and `tmem_op`.
- The post handlers mirror the supported families and call `POST_MEM_WRITE` for output buffers/fields populated by Xen.
- `XenHypercallTableEntry hypercall_table[]` is the dispatch table indexed by Xen hypercall number. `ML_(get_xen_hypercall_entry)(UInt sysno)` returns a table entry or the `bad_hyper` fallback.
- `DEFN_PRE_TEMPLATE(xen, hypercall)` and `DEFN_POST_TEMPLATE(xen, hypercall)` are the generic entry points used by the surrounding syswrap layer; they also store the consumed argument count in `ARG8`.

## Control Flow

The core flow starts in the generic Xen pre/post templates. They use `SYSNO` to fetch a `XenHypercallTableEntry`, set `ARG8` to the handler's declared argument count, and invoke the registered before/after function. Missing entries route to `bad_before`, which prints an unhandled-hypercall warning and fails with `VKI_ENOSYS`.

Each `PRE(...)` handler prints a hypercall signature with `PRINT`, decodes the Xen suboperation from `ARG1` or from a struct header, and marks exact guest inputs with `PRE_MEM_READ` or expected output areas with `PRE_MEM_WRITE`. Complex families branch further on Xen interface version and nested command fields. For example, `PRE(sysctl)` first validates `interface_version`, then reads command-specific fields for readconsole, getdomaininfolist, cpupool, topology, NUMA, and debug-key operations. `PRE(domctl)` performs a similar version gate and then switches over a large domain-control union, including nested device, scheduler, affinity, HVM-context, shadow, memory-event, and monitor cases.

`POST(...)` handlers run only after successful hypercalls and mark memory written by Xen. They use the same command/version shape as the pre side, but focus on output fields, buffers, counts, bitmaps, and union members. Unsupported post cases generally call `bad_subop` or leave commands with no outputs alone.

## Dependencies

This file depends on the core syswrap framework (`pub_core_syswrap.h`, `priv_syswrap-generic.h`, `priv_syswrap-xen.h`), Xen ABI definitions from `pub_core_vki.h` and syscall numbers from `pub_core_vkiscnums.h`, Valgrind memory-access tracking macros, diagnostic/logging facilities, and thread/stacktrace support for warning reports. It also includes many core services because wrappers can interact with translation invalidation, debug info, scheduler state, signals, options, malloc/free, and client state through shared syswrap conventions.

## Integration Points

The main integration point is the Valgrind syscall wrapper dispatcher, which calls the `xen, hypercall` pre/post templates for Xen hypercalls. Tool-level memory checking receives the `PRE_MEM_READ`, `PRE_MEM_WRITE`, and `POST_MEM_WRITE` events generated here. Xen ABI structs and constants must match the kernel/Xen headers mirrored under Valgrind's `vki` layer. Diagnostics integrate with `VG_(dmsg)` and `VG_(get_and_pp_StackTrace)` so unsupported hypercalls are visible to users and bug reporters.

## Risks

The largest risk is ABI drift. Xen `sysctl`, `domctl`, HVM, event-channel, grant-table, and memory-operation structures are versioned and union-heavy; a missing version branch or stale field layout can cause false memory errors, missed invalid-memory reports, or inappropriate `ENOSYS` failures. Several handlers read fields before checking all semantic conditions, so pointer nullability and conditional fields must match Xen's actual access rules. The table is sparse and manually indexed; adding a hypercall requires both the wrapper and the correct argument count. The compat event-channel path has a different argument shape, so confusing native and compat forms would mis-mark memory.

## Test/Build Signals

Build coverage requires `ENABLE_XEN` and Xen `vki` definitions; without that macro the file contributes no handlers. Useful runtime signals include successful wrapping of supported Xen control-tool hypercalls without "unhandled hypercall", "unhandled subop", or "version not supported" warnings. Memory-checking tests should exercise both pre and post directions: input-only calls such as scheduler remote shutdown, output-producing calls such as `xen_version`, grant-table setup, `sysctl` physinfo/topology/numainfo, and versioned `domctl` get/set operations. Regression cases should include unsupported suboperations to confirm deterministic failure and diagnostic behavior.
