# Research: sources/systemtap/runtime/vsprintf.c

Source group: `group-007660-49217c3f4245`
Grouped report: `Docs/researches/groups/group-007660-49217c3f4245_research.md`

## `sources/systemtap/runtime/vsprintf.c`
- Purpose: custom formatter for SystemTap runtime printing, including integer/string/memory/binary formatting and exact-size precomputation for print-buffer reservation.
- Important symbols: `number()`/`number_size()` must stay behaviorally paired; `_stp_vsprint_char*`, `_stp_vsprint_memory*`, `_stp_vsprint_binary*`; `_stp_vsnprintf()` has two modes: sizing/allocation when `buf == NULL`, and normal formatting when `buf != NULL`.
- Dependencies/config: uses `print.h`, transport buffer constants, kernel helpers like `do_div`, and runtime print-buffer reservation/locking APIs.
- Integration role: core formatting engine for runtime `printf`-style output and print-buffer management.
- Risks/study notes: paired “size then render” logic is easy to desynchronize; `%M`/`%m` dereference user/kernel memory directly via runtime helpers; locking and reservation happen inside formatting when `buf == NULL`.
