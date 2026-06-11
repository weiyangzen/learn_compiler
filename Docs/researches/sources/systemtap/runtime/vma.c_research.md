# Research: sources/systemtap/runtime/vma.c

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/vma.c`
- Purpose: runtime VMA tracking and address-to-module/path association for userspace mappings, including vdso detection.
- Important symbols: `_stp_vma_match_vdso()` matches loaded vdso by build-id bytes; task-finder callbacks `_stp_vma_exec_cb()`, `_stp_vma_mmap_cb()`, `_stp_vma_munmap_cb()` maintain VMA map info; `_stp_vma_init()` registers the callbacks and initializes VMA map storage.
- Dependencies/config: requires `sym.h`, `stp_string.c`, `task_finder_vma.c`, task-finder support macros, and access-process-vm helpers.
- Integration role: feeds userspace address resolution needed by unwinding, symbol lookup, and path reporting.
- Risks/study notes: mmap tracking is system-wide unless constrained by `_stp_target`; vdso matching reads target memory byte-by-byte and depends on translator/runtime build-id agreement.
