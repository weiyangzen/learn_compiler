# Research: sources/lttng-modules/include/ringbuffer/vfs.h

Source group: `group-007304-952e099d24af`
Grouped report: `Docs/researches/groups/group-007304-952e099d24af_research.md`

## `sources/lttng-modules/include/ringbuffer/vfs.h`
VFS-facing API and ioctl namespace for ring buffers. It declares file ops, open/release/poll/splice/mmap/ioctl helpers, and defines the kernel ABI command numbers used by userspace.
Important symbols are `lib_ring_buffer_file_operations` and the `LTTNG_KERNEL_ABI_RING_BUFFER_*` ioctl constants, including compat aliases and newer packet-population operations. Integration role is ABI-critical: these numbers and argument structures define the kernel/userspace stream interface. Risks are ioctl ABI stability and compat-mode correctness.
