# Research: sources/systemtap/scripts/dump-syscalls.sh

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/scripts/dump-syscalls.sh`
- Purpose: generates architecture-specific syscall-number tapsets from strace’s syscall tables.
- Important symbols/configuration: `STRACE_SRC` points at strace source; `__dump_syscalls()` preprocesses headers with `cpp` and emits `__syscall_*_{num2name,name2num}` assignments; `__generate_tapset()` writes conditional tapset files for each arch.
- Dependencies: `cpp`, `awk`, `tr`, `sort`, `mktemp`, strace source tree layout, and writable tapset output paths.
- Integration role: code generation pipeline for SystemTap syscall database tapsets.
- Risks/study notes: relies on specific strace header naming/layout; RISC-V 32-bit is explicitly approximated using riscv64 tables; script overwrites generated tapset files.
