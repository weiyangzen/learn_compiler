# Research: sources/pahole/lib/ctracer_relay.c

## Purpose
`ctracer_relay.c` is the Linux kernel relay-channel backend for ctracer. It creates a debugfs relay named `ctracer`, accepts generated method-hook events, writes trace records plus object state into the relay buffer, and exports the hook to other GPL kernel code.

## Important APIs/Data Structures
- Static `struct rchan *ctracer__rchan` is the relay channel.
- Relay callbacks implement sub-buffer acceptance, debugfs file creation, and debugfs file removal.
- `ctracer__method_hook()` reserves relay space for `struct trace_entry + state_len`, fills metadata, and calls generated `ctracer__class_state()` to append object state.
- `module_init()` and `module_exit()` register relay channel setup and teardown.

## Control Flow
Module initialization calls `relay_open("ctracer", NULL, 512 * 1024, 64, ...)`. Each hook invocation ignores `NULL` objects, reserves space in the channel, writes timestamp/probe/object/function metadata, and copies state after the record header. The sub-buffer callback accepts new sub-buffers unless the buffer is full; it logs the full-buffer warning only once. Module exit closes the relay channel.

## Dependencies
This is kernel code and depends on `linux/kernel.h`, `debugfs`, `fs`, `percpu`, `relay`, `sched`, `string`, and `module` APIs. It includes `ctracer_relay.h` for the trace record definition and depends on generated `ctracer__class_state()`.

## Integration Points
The Makefile builds this with generated `ctracer_collector.o` into `ctracer.ko`. User-space or post-processing tools consume the relay data from debugfs, and `ctracer2ostra`/`ostra-cg` convert it into callgraph reports.

## Risks
The code assumes `ctracer__rchan` is initialized before hooks fire. Dropped records are silent when `relay_reserve()` returns `NULL`, except for the sub-buffer-full warning path. The use of `t + sizeof(*entry)` relies on GNU void-pointer arithmetic accepted by kernel builds. State layout must match the parser generated for the same traced class.

## Test/Build Signals
Kernel module compilation verifies API compatibility with the target kernel. Runtime signals include creation of the debugfs relay files, no initialization error log, successful exported hook calls, and readable relay output that downstream conversion tools can parse.
