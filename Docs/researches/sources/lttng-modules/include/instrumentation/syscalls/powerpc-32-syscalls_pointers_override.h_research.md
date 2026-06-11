# Research: sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_pointers_override.h

Source group: `group-007301-c52c4a4e7495`
Grouped report: `Docs/researches/groups/group-007301-c52c4a4e7495_research.md`

## `sources/lttng-modules/include/instrumentation/syscalls/powerpc-32-syscalls_pointers_override.h`
- Purpose: PPC-specific manual corrections layered on top of the generated pointer-syscall header.
- Important symbols/config: `OVERRIDE_TABLE_32_mmap2` suppresses generated table handling for `mmap2`; `OVERRIDE_32_pipe` replaces the default `pipe` event so `fildes` is emitted as `ctf_user_array(int, ..., 2)` instead of a raw pointer. In table mode it explicitly registers `execve` and `clone`.
- Dependencies: relies on the same LTTng tracepoint macros as the generated file and is included before generic overrides, so it can preempt generated definitions.
- Integration role: fixes PPC trace readability where the generator’s generic pointer treatment is too weak, and restores missing table entries that the generic generation path does not handle as desired.
- Risks/study notes: this file is intentionally sparse, so PPC behavior is mostly inherited from generated output. The split between event override and table override means both halves must stay aligned; otherwise tracing metadata and syscall-number registration can diverge.
