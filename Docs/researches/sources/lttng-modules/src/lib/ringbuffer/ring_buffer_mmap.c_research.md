# Research: sources/lttng-modules/src/lib/ringbuffer/ring_buffer_mmap.c

Source group: `group-007305-9be76163890a`
Grouped report: `Docs/researches/groups/group-007305-9be76163890a_research.md`

## `sources/lttng-modules/src/lib/ringbuffer/ring_buffer_mmap.c`
Purpose: mmap support exposing the current reader-visible subbuffer to userspace. Important symbols: version-adapted `lib_ring_buffer_fault*`, `lib_ring_buffer_mmap()`, and `vfs_lib_ring_buffer_mmap()`, with VMA setup via `VM_DONTEXPAND` and PFN lookup through `lib_ring_buffer_read_get_pfn()`. Dependencies/integration: depends on frontend/backend reader state and kernel VM fault ABI differences across versions/RHEL backports. Risks/study notes: mapping is restricted to the reader-owned subbuffer window; wrong offsets fault with `SIGBUS`, so userspace must follow the ioctl protocol correctly.
