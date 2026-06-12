# Research: sources/valgrind/coregrind/m_mach/mach_basics.c

## Purpose

`mach_basics.c` provides minimal Darwin Mach runtime glue needed by Valgrind core: task/thread self ports, MIG reply port handling, page-size globals, and basic Mach initialization.

## Important APIs and Data Structures

- Globals `vm_page_shift`, `vm_page_size`, and `mach_task_self_` mirror common Mach/libSystem state expected by Mach clients.
- `mach_thread_self()` calls the assembly `thread_self_trap`.
- `mig_get_reply_port()` lazily obtains and caches one `mach_reply_port`.
- `mach_msg_destroy`, `mig_dealloc_reply_port`, and `mig_put_reply_port` are stubs.
- `VG_(mach_init)` initializes the cached reply port, task self port, and page-size globals.

## Control Flow

At startup, `VG_(mach_init)` resets the reply cache, obtains the task port through `task_self_trap`, assigns a fixed page shift of 12 and page size of 4096, then asserts consistency. Later MIG callers ask `mig_get_reply_port` for a cached reply port; the code does not allocate one per thread.

## Dependencies

The file is Darwin-only and depends on core basics, public Mach declarations, assertions, `<mach/mach.h>`, and `<mach/machine/ndr_def.h>`. It also depends on assembly trap symbols from the Darwin Mach trap files.

## Integration Points

Mach wrappers and MIG-generated or MIG-like code use these symbols instead of libSystem's Mach support. `mach_msg.c` supplies the corresponding message send/receive wrapper, while the assembly files supply the kernel trap entry points.

## Risks

The cached single reply port is a simplification and may be unsafe if Valgrind performs blocking MIG calls concurrently. Page size is hard-coded rather than queried from `host_page_size`, so it assumes supported Darwin targets use 4 KiB pages in this context. Stubbed destruction/deallocation functions may leak or skip cleanup expected by fuller MIG users.

## Test and Build Signals

Signals include Darwin builds linking without libSystem Mach helpers, successful early `VG_(mach_init)`, valid task/thread self port retrieval, and MIG operations that do not require per-thread reply-port semantics or full `mach_msg_destroy` behavior.
